# Лабораторная работа №1 — Ansible-роль для установки OpenSearch 3.8 (single-node)

## Содержание

1. [Цель работы](#1-цель-работы)
2. [Используемое окружение](#2-используемое-окружение)
3. [Структура проекта](#3-структура-проекта)
4. [Схема сети и проброс портов](#4-схема-сети-и-проброс-портов)
5. [Реализация роли](#5-реализация-роли)
6. [Параметризация роли](#6-параметризация-роли)
7. [Handlers и автозапуск](#7-handlers-и-автозапуск)
8. [Команды запуска](#8-команды-запуска)
9. [Проверка работоспособности](#9-проверка-работоспособности)
10. [Список скриншотов](#10-список-скриншотов)
11. [Возникшие сложности и их решения](#11-возникшие-сложности-и-их-решения)
12. [Вывод](#12-вывод)

---

## 1. Цель работы

Разработать Ansible-роль для установки и настройки **OpenSearch 3.8** и **OpenSearch Dashboards 3.8** в режиме **single-node** на удалённой Linux-машине без использования Docker и сторонних ролей.

---

## 2. Используемое окружение

| Компонент | Версия / параметры |
|---|---|
| Управляющая машина (control node) | Windows 10 (сборка 19045) |
| Среда запуска Ansible | WSL2, Ubuntu 24.04 LTS |
| Ansible | ansible-core 2.17.14 |
| Целевая машина (managed node) | Ubuntu 26.04 LTS |
| Сеть VM | NAT + проброс портов |
| Пользователь на target | `denlab` |
| OpenSearch | 3.8.0 |
| OpenSearch Dashboards | 3.8.0 |

---

## 3. Структура проекта

```
Lab1/
├── site.yml
├── inventory.ini                 # не коммитится
├── inventory.ini.example
├── .gitignore
├── Screenshots/
└── roles/
    └── opensearch/
        ├── defaults/
        │   └── main.yml                  # только параметры для пользователя
        ├── vars/
        │   └── main.yml                  # ссылки на артефакты (не для переопределения)
        ├── handlers/
        │   └── main.yml
        ├── meta/
        │   └── main.yml
        ├── tasks/
        │   ├── main.yml
        │   ├── install_opensearch.yml    # установка Server
        │   ├── install_dashboards.yml    # установка Dashboards
        │   ├── configure_opensearch.yml  # настройка Server
        │   ├── configure_dashboards.yml  # настройка Dashboards
        │   ├── service.yml
        │   └── verify.yml
        ├── templates/
        │   └── ... (5 шаблонов .j2)
        └── README.md
```

**Логика разделения:** Параметры, которые могут меняться в зависимости от окружения (версии, порты, heap), вынесены в `defaults/`. Ссылки на скачивание дистрибутивов (структура URL которых является внутренней логикой роли) вынесены в `vars/`. Задачи разделены по компонентам (Server и Dashboards) для модульности.

---

## 4. Схема сети и проброс портов

Используется тип сети **NAT** с пробросом портов.

![Правила проброса портов](Screenshots/Скриншот-20261016-172618.jpg)

| Имя | Порт хоста | Порт гостя |
|---|---|---|
| `ssh` | 2222 | 22 |
| `opensearch` | 9200 | 9200 |
| `dashboards` | 5601 | 5601 |

Из-за особенностей WSL2 подключение идёт через IP Windows-хоста (`172.25.96.1`), а не `127.0.0.1`.

![IP route и SSH из WSL](Screenshots/Скриншот-20261016-175120.jpg)

---

## 5. Реализация роли

Роль разбита на логические файлы:
- `install_opensearch.yml` и `install_dashboards.yml` — скачивание, распаковка, создание пользователей и базовых директорий.
- `configure_opensearch.yml` и `configure_dashboards.yml` — настройка sysctl, генерация конфигов из Jinja2-шаблонов (включая вынос heap в `jvm.options.d`).
- `service.yml` — создание systemd-юнитов.
- `verify.yml` — проверка готовности API.

---

## 6. Параметризация роли

Все настройки вынесены в `defaults/main.yml` и могут быть переопределены.

| Параметр | Значение по умолчанию | Назначение |
|---|---|---|
| `opensearch_version` | `3.8.0` | Версия OpenSearch |
| `opensearch_dashboards_version` | `3.8.0` | Версия Dashboards |
| `opensearch_arch` | `x64` | Архитектура |
| `opensearch_cluster_name` | `opensearch-single` | Имя кластера |
| `opensearch_bind_host` | `0.0.0.0` | Адрес прослушивания |
| `opensearch_http_port` | `9200` | HTTP-порт |
| `opensearch_heap_size` | `1g` | Размер heap JVM |
| `opensearch_wait_retries` | `30` | Попытки проверки API |

---

## 7. Handlers и автозапуск

При изменении конфигурационных файлов (`opensearch.yml`, `jvm.options.d/heap.options` и т.д.) срабатывают handlers `restart opensearch` и `restart opensearch-dashboards`. Перезапуск не происходит, если файлы не менялись.

Автозапуск обеспечивается параметром `enabled: true` в модуле `ansible.builtin.systemd`.

![systemctl is-enabled](Screenshots/Скриншот-20261016-183814.jpg)

---

## 8. Команды запуска

### 8.1. Установка зависимостей (в WSL)

```bash
sudo apt update
sudo apt install -y python3-pip sshpass
pip3 install --user ansible-core
export PATH="$HOME/.local/bin:$PATH"
```

### 8.2. Файл `inventory.ini`

```ini
[opensearch]
172.25.96.1 ansible_port=2222 ansible_user=denlab ansible_password=1234 ansible_become_password=1234 ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

![Содержимое inventory.ini](Screenshots/Скриншот-20261016-175209.jpg)

### 8.3. Файл `site.yml`

```yaml
---
- name: Install OpenSearch single-node
  hosts: opensearch
  become: true
  roles:
    - opensearch
```

### 8.4. Проверка связи с целевой машиной

```bash
ansible -i inventory.ini opensearch -m ping
```

![ansible ping pong](Screenshots/Скриншот-20261016-175642.jpg)

### 8.5. Запуск playbook

```bash
ansible-playbook -i inventory.ini site.yml -K
```

*(Флаг `-K` запрашивает пароль sudo).*

---

## 9. Проверка работоспособности

Итог первого запуска: `ok=24 changed=7 unreachable=0 failed=0`.

![PLAY RECAP успех](Screenshots/Скриншот-20261016-183638.jpg)

Запрос `GET _cluster/health`:

```bash
curl -s http://172.25.96.1:9200/_cluster/health?pretty
```

```json
{
  "cluster_name" : "opensearch-single",
  "status" : "green",
  "number_of_nodes" : 1,
  "active_shards_percent_as_number" : 100.0
}
```

![curl cluster health](Screenshots/Скриншот-20261016-183924.jpg)

Проверка версии (3.8.0):

![Версия OpenSearch](Screenshots/Скриншот-20261016-183753.jpg)

Статус сервиса (`Active: active (running)`):

![systemctl status](Screenshots/Скриншот-20261016-183838.jpg)

Идемпотентность при повторном запуске:

![PLAY RECAP повторный](Screenshots/Скриншот-20261016-183734.jpg)

Веб-интерфейс Dashboards:

![Dashboards UI](Screenshots/Скриншот-20261016-183904.jpg)


---

## 10. Возникшие сложности и их решения

1. **Bridged Adapter не работал:** Переключились на NAT + проброс портов.
2. **WSL2 loopback:** Ansible из WSL2 не видел `127.0.0.1`, использовали IP Windows-хоста.
3. **Недоступность Galaxy:** Заменили `ansible.posix.sysctl` на `ansible.builtin.command` + `lineinfile`.
4. **Ошибка `NoClassDefFoundError`:** Исправили логику работы с `jvm.options`, вынеся heap в `jvm.options.d/heap.options`.
5. **Права доступа к `/opt/`:** Выполнили `chown -R opensearch:opensearch` после распаковки.
6. **Таймаут API:** Сбросили `systemctl reset-failed opensearch`.

---

## 11. Вывод

В ходе лабораторной работы разработана модульная Ansible-роль, которая устанавливает и настраивает OpenSearch 3.8 в режиме single-node. Роль соответствует всем требованиям, параметризована, использует Jinja2, handlers и проверку API. Кластер успешно запущен и возвращает статус `green`.