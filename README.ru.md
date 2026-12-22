# Ansible Homelab Deploy

[![Pipeline-Test](https://github.com/Leschock-Syu/homelab-ansible-deploy/actions/workflows/lint.yml/badge.svg)](https://github.com/Leschock-Syu/homelab-ansible-deploy/actions/workflows/lint.yml)

Ansible-плейбук для автоматического развёртывания и настройки домашнего сервера на базе Debian/Ubuntu с нуля: от установки базовых консольных утилит и Docker Engine до генерации секретов и запуска инфраструктуры из репозитория [homelab-docker](https://github.com/Leschock-Syu/homelab-docker).

## Что делает плейбук (`DockerHomelab.yml`)

1. **Установка базовых пакетов** (`neofetch`, `tmux`, `htop`, `curl`, `sudo`, `micro`, `git`) с предварительным обновлением кэша `apt`.
2. **Проверка прав `sudo`** — убеждается, что целевой пользователь добавлен в группу `sudo`.
3. **Проброс публичного SSH-ключа** — добавляет ваш локальный публичный ключ (`ssh_public_key_path`) в `~/.ssh/authorized_keys` на сервере для входа без пароля.
4. **Освобождение 53-го порта на Ubuntu** — отключает `DNSStubListener` в `/etc/systemd/resolved.conf`, задаёт резервные DNS (`1.1.1.1`, `8.8.8.8`) и переключает симлинк `/etc/resolv.conf` на `/run/systemd/resolve/resolv.conf` (на Debian пропускается автоматически), чтобы AdGuard Home мог занять порт `53`.
5. **Загрузка официального скрипта Docker** (`get.docker.com`) в `/tmp/get-docker.sh`.
6. **Установка Docker Engine и Docker Compose v2** (идемпотентно — шаг пропускается, если `/usr/bin/docker` уже существует).
7. **Настройка прав Docker** — добавляет пользователя в группу `docker` для работы без `sudo`.
8. **Настройка зеркал Docker Hub** — копирует `daemon.json` в `/etc/docker/daemon.json` и перезапускает службу Docker через обработчик (handler) для обхода ограничений и ускорения загрузки образов.
9. **Клонирование инфраструктуры** — скачивает репозиторий `homelab-docker` в домашнюю директорию пользователя (`/home/<user>/homelab-docker`).
10. **Создание Docker-сети** — поднимает внешнюю виртуальную сеть `homelab_net`.
11. **Генерация `.env`** — подставляет переменные из локального файла `secrets.yml` в шаблон `env.j2` и сохраняет готовый `.env` на сервере с правами `0600`.
12. **Запуск контейнеров** — поднимает основной стек и подключённый через `include` стек мониторинга с помощью `docker compose`.

---

## Требования

* **Управляющий узел (ваш ПК):** установленный `ansible` / `ansible-core` (Python 3).
* **Целевой сервер:** чистая ОС на базе Debian или Ubuntu с настроенным SSH-доступом.
* **Коллекции Ansible:** Плейбук использует `community.docker` и `ansible.posix`. При минимальной установке `ansible-core` установите их перед запуском:

```bash
ansible-galaxy collection install community.docker ansible.posix
```


*(Проверить, установлена ли она уже у вас, можно командой `ansible-galaxy collection list`.)*

---

## Структура репозитория

* `DockerHomelab.yml` — основной плейбук с подробными комментариями по каждой задаче.
* `ansible.cfg` — локальная конфигурация Ansible (путь к инвентарю по умолчанию, отключение `.retry`-файлов и проверки SSH-ключей).
* `hosts.ini.example` — шаблон файла инвентаря.
* `secrets.yml.example` — шаблон файла с переменными и паролями.
* `env.j2` — Jinja2-шаблон для генерации итогового `.env` на сервере.
* `daemon.json` — Конфигурация зеркал реестра Docker Hub

---

## Подготовка и запуск

### 1. Клонируйте репозиторий

```bash
git clone https://github.com/Leschock-Syu/homelab-ansible-deploy
cd homelab-ansible-deploy
```

### 2. Настройте инвентарь и секреты

Скопируйте шаблоны конфигурации в рабочие файлы (они уже добавлены в `.gitignore` и не попадут в Git):

```bash
cp hosts.ini.example hosts.ini
cp secrets.yml.example secrets.yml
```

Откройте оба файла и заполните своими данными:
* В **`hosts.ini`** укажите IP-адрес сервера и имя пользователя (`ansible_user`), под которым идёт подключение по SSH.
* В **`secrets.yml`** укажите пароли, токены и путь к вашему локальному публичному SSH-ключу (`ssh_public_key_path`).

### 3. Проверьте синтаксис (опционально)

```bash
ansible-playbook --syntax-check DockerHomelab.yml
```

### 4. Запустите развёртывание

**Вариант А — стандартный запуск** (если при установке Debian не задавался пароль `root` и у пользователя уже есть права `sudo`):

```bash
ansible-playbook DockerHomelab.yml -K
```
*(Введите пароль вашего обычного пользователя для `sudo`.)*

**Вариант Б — первый запуск на сервере без `sudo` у пользователя** (если при установке Debian задавался отдельный пароль для `root`):

```bash
ansible-playbook DockerHomelab.yml --become-method=su -K
```
*(Введите пароль от учётной записи `root`. Плейбук сам установит `sudo` и добавит вашего пользователя в нужную группу — все последующие запуски можно делать по Варианту А.)*

> **Примечание:** При **самом первом запуске** (пока SSH-ключ ещё не проброшен на сервер) добавьте флаг `-k` для запроса пароля SSH (`-kK`). При всех последующих запусках флаг `-k` больше не потребуется.
