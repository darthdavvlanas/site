# Развёртывание Lighthouse для ClickHouse с помощью Ansible

Плейбук [`site.yml`](site.yml) устанавливает [Lighthouse](https://github.com/VKCOM/lighthouse) на узлы группы `lighthouse` и публикует веб-интерфейс через Nginx на порту `80`. В браузере можно просматривать таблицы ClickHouse, фильтровать данные и выполнять SQL-запросы на чтение.

**Сейчас запускается только Lighthouse.** Секции ClickHouse и Vector закомментированы и в [плейбуке](site.yml), и в [списке зависимостей](requirements.yml). Для просмотра данных нужен уже работающий сервер ClickHouse, доступный из браузера.

## Состав стенда

Адреса взяты из [`inventory/prod.yml`](inventory/prod.yml). Перед запуском замените их на адреса своих машин.

| Группа | Хост | IP-адрес | Что делает текущий плейбук |
|---|---|---|---|
| `lighthouse` | `lighthouse-01` | `10.65.6.203` | Устанавливает Lighthouse и Nginx |
| `lighthouse` | `ubuntu-01` | `10.65.6.200` | Устанавливает Lighthouse и Nginx |
| `clickhouse` | `clickhouse-01` | `10.65.6.201` | Не изменяет сервер базы данных |
| `vector` | `vector-01` | `10.65.6.202` | Не изменяет сборщик логов |

Nginx отдаёт браузеру статические файлы Lighthouse. Запросы к ClickHouse выполняет сам браузер: [шаблон Nginx](https://github.com/darthdavvlanas/lighthouse/blob/main/templates/nginx.conf.j2) не проксирует их на сервер базы данных. Поэтому доступность веб-страницы на порту `80` и доступность ClickHouse на порту `8123` проверяются отдельно.

## Быстрый запуск

На управляющей машине нужны Ansible и Git. На целевых узлах нужны SSH-доступ, Python 3, systemd, утилиты для распаковки `.tar.gz`, доступ к GitHub и репозиториям пакетов. Пользователю SSH нужны права на повышение привилегий: в плейбуке задано `become: true`.

> **Перед запуском:** роль заменяет основной файл `/etc/nginx/nginx.conf`, а не добавляет отдельный виртуальный хост. Если Nginx уже обслуживает другие сайты, сначала сравните их настройки с шаблоном роли. При изменении существующего файла Ansible создаёт резервную копию.

### Получить проект и настроить инвентарь

```bash
git clone https://github.com/darthdavvlanas/site.git
cd site
ansible-inventory --graph
```

Выполняйте команды из корня проекта. Файл [`ansible.cfg`](ansible.cfg) задаёт инвентарь `./inventory/prod.yml`, каталог ролей `./roles` и автоматический поиск Python. Если имя пользователя SSH отличается от локального, задайте `ansible_user` в инвентаре или передайте `-u ИМЯ_ПОЛЬЗОВАТЕЛЯ`.

### Установить роль

В [`requirements.yml`](requirements.yml) указан SSH-адрес [роли Lighthouse](https://github.com/darthdavvlanas/lighthouse). Если на управляющей машине настроен SSH-доступ к GitHub, выполните:

```bash
ansible-galaxy role install -r requirements.yml -p ./roles
```

Если ключ для GitHub не настроен, вместо предыдущей команды установите публичную роль по HTTPS:

```bash
ansible-galaxy role install 'git+https://github.com/darthdavvlanas/lighthouse.git,main,lighthouse' -p ./roles
```

Каталог `roles/` исключён из Git через [`.gitignore`](.gitignore). После клонирования проекта на другую машину установку зависимостей нужно повторить.

### Проверить цели и запустить плейбук

```bash
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --list-hosts
ansible lighthouse -m ansible.builtin.ping
ansible-playbook site.yml --diff
```

Первые две команды проверяют синтаксис и список целей без подключения к серверам. Команда `ping` проверяет подключение Ansible и запуск Python. Если для `sudo` требуется пароль, добавьте к запуску плейбука `--ask-become-pass`.

Чтобы сначала развернуть интерфейс только на одном узле, вместо последней команды выполните:

```bash
ansible-playbook site.yml --limit lighthouse-01 --diff
```

## Как работает роль

1. **Загрузка и распаковка.** [Задачи установки Lighthouse](https://github.com/darthdavvlanas/lighthouse/blob/main/tasks/install_lighthouse.yml) скачивают архив ветки `master` проекта VKCOM на каждый целевой узел, создают `/var/www/lighthouse` и распаковывают туда файлы. Если `lighthouse-master/index.html` уже существует, распаковка пропускается. Повторный запуск сам по себе не обновляет уже распакованный интерфейс.
2. **Настройка Nginx.** [Задачи установки Nginx](https://github.com/darthdavvlanas/lighthouse/blob/main/tasks/install_nginx.yml) устанавливают пакет через системный менеджер пакетов и формируют конфигурацию из шаблона. Перед заменой файла Ansible проверяет новый конфиг командой `nginx -t -c %s`, где `%s` обозначает временный файл.
3. **Права на файлы.** [Роль](https://github.com/darthdavvlanas/lighthouse/blob/main/tasks/nginx_permissions.yml) рекурсивно назначает владельца и группу для каталога Lighthouse: `www-data` в семействе Debian и `nginx` в остальных случаях. В семействе Red Hat при включённом SELinux устанавливается контекст `httpd_sys_content_t`.
4. **Запуск службы.** При изменении конфигурации срабатывает [обработчик](https://github.com/darthdavvlanas/lighthouse/blob/main/handlers/main.yml) `Start nginx service`: он перечитывает конфигурацию systemd, включает автозапуск и перезапускает Nginx.

### Переменные Lighthouse

Значения заданы в [`defaults/main.yml` роли](https://github.com/darthdavvlanas/lighthouse/blob/main/defaults/main.yml). Переопределения для всей группы можно разместить в `group_vars/lighthouse.yml` рядом с плейбуком.

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `lighthouse_url` | [Архив VKCOM/lighthouse](https://github.com/VKCOM/lighthouse/archive/refs/heads/master.tar.gz) | Источник файлов интерфейса |
| `lighthouse_archive` | `/tmp/lighthouse.tar.gz` | Путь к архиву на целевом узле |
| `lighthouse_inst_dir` | `/var/www/lighthouse` | Базовый каталог для директивы `root` в Nginx |

Путь `/var/www/lighthouse` в задачах распаковки и назначения прав указан напрямую. Не меняйте только `lighthouse_inst_dir`: иначе Nginx будет искать файлы не там, куда их распаковала роль.

## Проверка результата

После запуска проверьте, что у обоих узлов в `PLAY RECAP` указано `failed=0` и `unreachable=0`. Затем проверьте службу и HTTP-ответ:

```bash
ansible lighthouse -b -m ansible.builtin.command -a 'nginx -t'
ansible lighthouse -m ansible.builtin.command -a 'systemctl is-active nginx'
curl -fsSI http://10.65.6.203/
curl -fsSI http://10.65.6.200/
```

Ожидаются состояние `active` и HTTP-статус `200`. Откройте в браузере [Lighthouse на lighthouse-01](http://10.65.6.203/) или [Lighthouse на ubuntu-01](http://10.65.6.200/). Адреса из примера доступны только при наличии маршрута в сеть стенда.

Если интерфейс открылся, но данные не загружаются, проверьте HTTP-интерфейс ClickHouse с машины, на которой запущен браузер:

```bash
curl -fsS http://10.65.6.201:8123/ping
```

Ответ `Ok.` подтверждает доступность сервера, но не права на чтение таблиц. Для работы с базой укажите в Lighthouse адрес ClickHouse и используйте учётную запись с необходимыми правами.

## Как подключить ClickHouse и Vector

Для полного стенда [Vector](https://github.com/darthdavvlanas/vector) читает системные логи и отправляет их в таблицу `logs.system_logs` в [ClickHouse](https://github.com/darthdavvlanas/ansible-clickhouse). Lighthouse позволяет просматривать эти данные. В текущей версии проекта эта цепочка автоматически не разворачивается.

1. Добавьте роли `clickhouse` и `vector` в существующий список `roles:` в `requirements.yml`, сохранив `lighthouse`. Для Fedora 44 с DNF5 используйте приведённый ниже форк вместо закомментированной роли `AlexeySetevoi` версии `1.13`.

   ```yaml
   - name: clickhouse
     src: https://github.com/darthdavvlanas/ansible-clickhouse.git
     scm: git
     version: master

   - name: vector
     src: https://github.com/darthdavvlanas/vector.git
     scm: git
     version: main
   ```

2. Раскомментируйте соответствующие блоки в `site.yml`, сохранив порядок ClickHouse, Vector, Lighthouse. Повторно установите зависимости и проверьте список целей через `ansible-playbook site.yml --list-hosts`.
3. Сначала запустите `ansible-playbook site.yml --limit clickhouse`. До запуска Vector подготовьте базу `logs`, таблицу `system_logs` и доступ к HTTP-интерфейсу ClickHouse с узла `vector-01`. По умолчанию роль ClickHouse слушает только локальные адреса. Не открывайте беспарольный доступ для всей сети.
4. Убедитесь, что пользователь службы Vector может читать хотя бы один из файлов `/var/log/messages` или `/var/log/syslog`. Запустите `ansible-playbook site.yml` и проверьте появление записей в таблице.
