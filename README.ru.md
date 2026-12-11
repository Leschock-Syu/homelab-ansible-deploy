# Ansible Homelab Deploy

[![Pipeline-Test](https://github.com/Leschock-Syu/homelab-ansible-deploy/actions/workflows/lint.yml/badge.svg)](https://github.com/Leschock-Syu/homelab-ansible-deploy/actions/workflows/lint.yml)

Ansible-плейбук для автоматического развёртывания и настройки домашнего сервера на базе Debian/Ubuntu с нуля: от установки базовых консольных утилит и Docker Engine до генерации секретов и запуска инфраструктуры из репозитория [homelab-docker](https://github.com/Leschock-Syu/homelab-docker).

## Что делает плейбук (`DockerHomelab.yml`)

1. **Установка базовых пакетов** (`neofetch`, `tmux`, `htop`, `curl`, `sudo`, `micro`, `git`) с предварительным обновлением кэша `apt`.
2. **Проверка прав `sudo`** — убеждается, что целевой пользователь добавлен в группу `sudo`.
3. **Загрузка официального скрипта Docker** (`get.docker.com`) в `/tmp/get-docker.sh`.
4. **Установка Docker Engine и Docker Compose v2** (идемпотентно — шаг пропускается, если `/usr/bin/docker` уже существует).
5. **Настройка прав Docker** — добавляет пользователя в группу `docker` для работы без `sudo`.
6. **Клонирование инфраструктуры** — скачивает репозиторий `homelab-docker` в домашнюю директорию пользователя (`/home/<user>/homelab-docker`).
7. **Создание Docker-сети** — поднимает внешнюю виртуальную сеть `homelab_net`.
8. **Генерация `.env`** — подставляет переменные из локального файла `secrets.yml` в шаблон `env.j2` и сохраняет готовый `.env` на сервере с правами `0600`.
9. **Запуск контейнеров** — поднимает основной стек и подключённый через `include` стек мониторинга с помощью `docker compose`.

---

## Требования

* **Управляющий узел (ваш ПК):** установленный `ansible` / `ansible-core` (Python 3).
* **Целевой сервер:** чистая ОС на базе Debian или Ubuntu с настроенным SSH-доступом.
* **Коллекция `community.docker`:** в плейбуке используются внешние модули `community.docker.docker_network` и `community.docker.docker_compose_v2`. Если вы используете минимальную сборку `ansible-core`, установите коллекцию перед запуском:

```bash
ansible-galaxy collection install community.docker
```

*(Проверить, установлена ли она уже у вас, можно командой `ansible-galaxy collection list`.)*

---

## Структура репозитория

* `DockerHomelab.yml` — основной плейбук с подробными комментариями по каждой задаче.
* `ansible.cfg` — локальная конфигурация Ansible (путь к инвентарю по умолчанию, отключение `.retry`-файлов и проверки SSH-ключей).
* `hosts.ini.example` — шаблон файла инвентаря.
* `secrets.yml.example` — шаблон файла с переменными и паролями.
* `env.j2` — Jinja2-шаблон для генерации итогового `.env` на сервере.

---

## Подготовка и запуск

### 1. Клонируйте репозиторий

```bash
git clone https://github.com/Leschock-Syu/<имя-этого-репозитория>.git
cd <имя-этого-репозитория>
```

### 2. Настройте инвентарь и секреты

Скопируйте шаблоны конфигурации в рабочие файлы (они уже добавлены в `.gitignore` и не попадут в Git):

```bash
cp hosts.ini.example hosts.ini
cp secrets.yml.example secrets.yml
```

Откройте оба файла и заполните своими данными:
* В **`hosts.ini`** укажите IP-адрес сервера и имя пользователя (`ansible_user`), под которым идёт подключение по SSH.
* В **`secrets.yml`** впишите реальные пароли и токены (Samba, DuckDNS, WireGuard, Grafana).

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
