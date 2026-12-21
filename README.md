# Сбор и просмотр логов: ClickHouse, Vector и Lighthouse

[Плейбук Ansible](site.yml) разворачивает стенд на четырёх узлах. Vector читает локальные журналы на `vector-01` и отправляет события в ClickHouse. На двух веб-серверах Nginx публикует [Lighthouse](https://github.com/VKCOM/lighthouse), через который можно просматривать таблицы и выполнять SQL-запросы на чтение.

**При первом запуске нужна таблица.** Роль ClickHouse создаёт базу `logs`, но не таблицу `logs.system_logs`. Чтобы Vector мог записывать события сразу после запуска, сначала [разверните ClickHouse и создайте таблицу](#первый-запуск), затем запустите остальные роли.

## Схема стенда

```mermaid
flowchart LR
    F["/var/log/messages или /var/log/syslog"] --> V["Vector · vector-01"]
    V -->|"JSONEachRow · HTTP 8123"| CH[("ClickHouse · logs.system_logs")]
    B["Браузер"] -->|"Загрузка интерфейса · HTTP 80"| L["Nginx + Lighthouse<br/>lighthouse-01 или ubuntu-01"]
    B -->|"Запросы к данным · HTTP 8123"| CH
```

| Группа Ansible | Узел | Адрес из [инвентаря](inventory/prod.yml) | Назначение |
|---|---|---|---|
| `clickhouse` | `clickhouse-01` | `10.65.6.201` | Хранение событий, HTTP-интерфейс на порту `8123` |
| `vector` | `vector-01` | `10.65.6.202` | Чтение локальных журналов и отправка событий |
| `lighthouse` | `lighthouse-01` | `10.65.6.203` | [Веб-интерфейс Lighthouse](http://10.65.6.203/) |
| `lighthouse` | `ubuntu-01` | `10.65.6.200` | [Вторая копия Lighthouse](http://10.65.6.200/) |

Vector собирает логи только с `vector-01`. Оба экземпляра Lighthouse отдают статические файлы, а [конфигурация Nginx](https://github.com/darthdavvlanas/lighthouse/blob/main/templates/nginx.conf.j2) не проксирует запросы к ClickHouse. Браузер обращается к базе напрямую.

## Как работает плейбук

Все три этапа [`site.yml`](site.yml) выполняются последовательно с повышением привилегий (`become: true`). Роли загружаются из репозиториев, перечисленных в [`requirements.yml`](requirements.yml).

1. **[ClickHouse](https://github.com/darthdavvlanas/ansible-clickhouse).** Роль определяет пакетный менеджер, устанавливает сервер и клиент, формирует конфигурацию и запускает `clickhouse-server`. После проверки готовности TCP-порта `9000` роль [создаёт отсутствующие базы](https://github.com/darthdavvlanas/ansible-clickhouse/blob/master/tasks/configure/db.yml). На Fedora 44 используется [DNF5](https://github.com/darthdavvlanas/ansible-clickhouse/blob/master/tasks/install/dnf5.yml).
2. **[Vector](https://github.com/darthdavvlanas/vector).** Роль создаёт системного пользователя `vector`, устанавливает бинарный файл и проверяет конфигурацию перед записью в `/etc/vector/vector.yaml`. [Источник](https://github.com/darthdavvlanas/vector/blob/main/templates/vector.yml.j2) читает `/var/log/messages` и `/var/log/syslog` с начала при первом обнаружении. Приёмник `clickhouse_sink` отправляет события на первый узел группы `clickhouse`. При изменении конфигурации или unit-файла обработчик перезапускает службу.
3. **[Lighthouse](https://github.com/darthdavvlanas/lighthouse).** Роль распаковывает интерфейс в `/var/www/lighthouse/lighthouse-master`, устанавливает Nginx и проверяет новый конфиг командой `nginx -t`. В семействе Red Hat при включённом SELinux файлам назначается контекст `httpd_sys_content_t`. При изменении конфига обработчик включает автозапуск и перезапускает Nginx.

> Роль Lighthouse [заменяет основной файл](https://github.com/darthdavvlanas/lighthouse/blob/main/tasks/install_nginx.yml) `/etc/nginx/nginx.conf` с резервным копированием, а не добавляет отдельный виртуальный хост. Если на узле уже есть сайты, проверьте шаблон до запуска.

## Настройки ClickHouse и доступ

В [`group_vars/clickhouse/vars.yml`](group_vars/clickhouse/vars.yml) заданы три переменные. Адреса вычисляются из инвентаря, поэтому при переносе стенда сначала обновите `ansible_host` у всех узлов.

| Переменная | Значение для текущего стенда | Результат |
|---|---|---|
| `clickhouse_listen_host_custom` | `10.65.6.201` | Сервер слушает адрес узла в дополнение к локальным адресам. |
| `clickhouse_networks_default` | `::1`, `127.0.0.1`, `10.65.6.202/32` | Для пользователей `default` и `readonly` разрешены локальные подключения и адрес первого узла группы `vector`. |
| `clickhouse_dbs_custom` | `name: logs`, `state: present` | База `logs` создаётся, если она отсутствует. |

В [роли Vector](https://github.com/darthdavvlanas/vector/blob/main/defaults/main.yml) задано `vector_clickhouse_use_default: true`. Без секции `auth` [HTTP-интерфейс ClickHouse](https://clickhouse.com/docs/concepts/features/connect-to-clickhouse/protocols/http) использует пользователя `default` с пустым паролем. В текущей конфигурации `--ask-vault-pass` не нужен.

**Используйте такой режим только в изолированной учебной сети.** Отдельный адрес рабочей станции с браузером в список доступа не добавлен. Для работы из другой сети настройте отдельного пользователя только для чтения с доступом с фактического IP клиента. Не открывайте беспарольный доступ для всей сети.

## Подготовка

- **Управляющая машина:** Git и Ansible. Для Fedora 44 с Python 3.14 рекомендуется `ansible-core` 2.20 или новее.
- **Целевые узлы:** SSH, Python 3, systemd, права `sudo`, доступ к репозиториям пакетов и архивам. Для Vector нужна архитектура x86_64, для распаковки архивов нужны `tar` и `gzip`. Роль ClickHouse проверяет SSE4.2; для DNF5 требуется `python3-libdnf5`.
- **Сеть:** контроллеру нужен SSH-доступ ко всем четырём узлам. С `vector-01` нужен доступ к `clickhouse-01:8123`. Браузеру нужны порт `80` выбранного веб-сервера и порт `8123` ClickHouse. Плейбук не меняет правила межсетевого экрана.

```bash
git clone https://github.com/darthdavvlanas/site.git
cd site
```

Замените адреса в [`inventory/prod.yml`](inventory/prod.yml) на свои. При необходимости задайте `ansible_user` или передайте `-u ИМЯ_ПОЛЬЗОВАТЕЛЯ`. Запускайте команды из корня проекта: [`ansible.cfg`](ansible.cfg) задаёт путь к инвентарю и локальный каталог `./roles`, который [не хранится в Git](.gitignore).

### Установка зависимостей

В `requirements.yml` указаны SSH-адреса GitHub. Если SSH-доступ к GitHub настроен, установите все роли одной командой:

```bash
ansible-galaxy role install -r requirements.yml -p ./roles
```

Если SSH-ключ для GitHub не настроен, вместо этой команды используйте HTTPS:

```bash
ansible-galaxy role install -p ./roles \
  'git+https://github.com/darthdavvlanas/ansible-clickhouse.git,master,clickhouse' \
  'git+https://github.com/darthdavvlanas/vector.git,main,vector' \
  'git+https://github.com/darthdavvlanas/lighthouse.git,main,lighthouse'
```

Версии ролей не закреплены. При повторной установке `ansible-galaxy` может пропустить уже установленные роли. Для обновления добавьте `--force` к выбранной команде, предварительно сохранив локальные правки в `roles/`.

### Проверка перед запуском

```bash
ansible-inventory --graph
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --list-hosts
ansible all -m ansible.builtin.ping
```

Ожидаются три группы и четыре узла: один ClickHouse, один Vector и два Lighthouse. Только последняя команда подключается к серверам и проверяет запуск Python. Если `sudo` запрашивает пароль, добавляйте `--ask-become-pass` к командам с повышением привилегий.

## Первый запуск

### Развернуть ClickHouse

На управляющей машине выполните:

```bash
ansible-playbook site.yml --limit clickhouse
```

На `clickhouse-01` проверьте наличие базы. Результат `1` означает, что база создана.

```bash
clickhouse-client --query 'EXISTS DATABASE logs'
```

### Создать таблицу для событий

На `clickhouse-01` запустите `clickhouse-client` и выполните SQL ниже. Это минимальная схема для текущего [шаблона Vector](https://github.com/darthdavvlanas/vector/blob/main/templates/vector.yml.j2), а не задача плейбука.

```sql
CREATE TABLE IF NOT EXISTS logs.system_logs
(
    received_at DateTime64(3) DEFAULT now64(3),
    host String,
    file String,
    message String
)
ENGINE = MergeTree
ORDER BY (host, received_at);
```

Поле `received_at` хранит время поступления записи в ClickHouse, а не время события в исходном журнале. Дополнительные поля Vector пропускаются благодаря `skip_unknown_fields: true`. Если таблица уже есть, `IF NOT EXISTS` не меняет её схему: проверьте её командой `DESCRIBE TABLE logs.system_logs;`.

### Запустить Vector и Lighthouse

На `vector-01` проверьте доступ к таблице. Для текущего инвентаря ожидается строка с именем `default` и числом записей, в том числе `0` для пустой таблицы.

```bash
curl --noproxy '*' -fsSG 'http://10.65.6.201:8123/' \
  --data-urlencode 'query=SELECT currentUser(), count() FROM logs.system_logs'
```

На управляющей машине запустите два оставшихся этапа:

```bash
ansible-playbook site.yml --limit 'vector:lighthouse'
```

Когда таблица подготовлена, все три роли можно запускать одной командой:

```bash
ansible-playbook site.yml
```

## Проверка результата

В `PLAY RECAP` проверьте `failed=0` и `unreachable=0` для всех целевых узлов. Затем с управляющей машины проверьте службы и обе страницы:

```bash
ansible clickhouse -m ansible.builtin.command -a 'systemctl is-active clickhouse-server'
ansible vector -m ansible.builtin.command -a 'systemctl is-active vector'
ansible lighthouse -m ansible.builtin.command -a 'systemctl is-active nginx'
ansible lighthouse -b -m ansible.builtin.command -a 'nginx -t'
curl -fsSI http://10.65.6.203/
curl -fsSI http://10.65.6.200/
```

Службы должны вернуть `active`, а Nginx на обоих адресах должен ответить `200 OK`. Чтобы проверить доставку данных, в `clickhouse-client` на `clickhouse-01` или в SQL-редакторе Lighthouse выполните:

```sql
SELECT received_at, host, file, message
FROM logs.system_logs
ORDER BY received_at DESC
LIMIT 10;
```

## Если данные не появляются

| Симптом | Что проверить |
|---|---|
| Vector возвращает `403 Forbidden` | Повторите HTTP-запрос с `vector-01`. Сверьте IP клиента с `clickhouse_networks_default` и способ входа с настройками пользователя. В журнале `/var/log/clickhouse-server/clickhouse-server.log` найдите причину отказа. |
| Проверка Vector прошла, но запись завершается ошибкой | [Проверка соединения](https://github.com/vectordotdev/vector/blob/v0.63.0/src/sinks/clickhouse/config.rs#L457-L475) выполняет `SELECT 1`, а не вставку. Проверьте таблицу, её схему, права на запись и вывод `sudo journalctl -u vector -n 50 --no-pager`. |
| Таблица пустая, ошибок записи нет | Проверьте, что хотя бы один из файлов `/var/log/messages` и `/var/log/syslog` существует, пополняется и доступен системному пользователю `vector`. Если логи ведутся только в journald, текущий файловый источник их не читает. |
| Lighthouse открывается, но таблицы недоступны | Проверьте с компьютера с браузером доступ к `http://10.65.6.201:8123/ping` и права учётной записи. Ответ `Ok.` подтверждает доступность сервера, но не разрешение на чтение таблиц. |
