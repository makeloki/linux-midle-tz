# Linux & Docker Infrastructure Lab

> **RU:** Практическая лабораторная работа по Linux, Docker и сетевой инфраструктуре.  
> **EN:** Hands-on lab covering Linux administration, Docker, networking, and MongoDB replication.

---

## 🇷🇺 Описание проекта

Практическое задание, охватывающее полный стек инфраструктурных навыков DevOps-инженера:
развёртывание виртуальных машин, настройка Docker-окружения, работа с MongoDB ReplicaSet,
настройка Nginx, SSL-сертификатов, сбор логов и мониторинг системных ресурсов.

## 🇬🇧 Project Description

A practical infrastructure lab covering the full DevOps skill stack:
virtual machine deployment, Docker environment setup, MongoDB ReplicaSet configuration,
Nginx reverse proxy, self-signed SSL certificates, container log collection, and system resource monitoring.

---

## 🏗️ Архитектура / Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        VM-app                           │
│  ┌─────────────┐  ┌──────────┐  ┌───────────────────┐  │
│  │ reaction-   │  │reaction- │  │reaction-           │  │
│  │ admin       │  │ api      │  │ storefront         │  │
│  └─────────────┘  └──────────┘  └───────────────────┘  │
└──────────────────────────┬──────────────────────────────┘
                           │ Nginx reverse proxy
┌──────────────────────────▼──────────────────────────────┐
│                      VM-www-db                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Nginx (HTTP → HTTPS redirect, self-signed SSL)  │   │
│  └──────────────────────────────────────────────────┘   │
│  firewalld: http, https, ssh + port 27017 internal only │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────┐
│                     VM-mongodb                          │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐            │
│  │ mongo-1  │   │ mongo-2  │   │ mongo-3  │            │
│  │(PRIMARY) │◄──│(SECONDARY│◄──│(SECONDARY│            │
│  └──────────┘   └──────────┘   └──────────┘            │
│              MongoDB ReplicaSet                         │
└─────────────────────────────────────────────────────────┘
```

---

## ✅ Выполненные задачи / Completed Tasks

| # | Задача (RU) | Task (EN) | Скриншот |
|---|-------------|-----------|----------|
| 1 | VM-app: VirtualBox + AlmaLinux, SSH по ключу | VM-app: VirtualBox + AlmaLinux, SSH key auth | — |
| 2 | Docker Engine, docker-compose, Reaction Commerce | Docker Engine, docker-compose, Reaction Commerce | [→](#-docker--reaction-commerce) |
| 3 | Кастомный образ MongoDB на VM-www-db | Custom MongoDB image on VM-www-db | [→](#-mongodb) |
| 4 | Nginx как reverse proxy, перенаправление на VM-app | Nginx reverse proxy forwarding to VM-app | — |
| 5 | HTTPS с самоподписанным SSL, редирект http→https | HTTPS with self-signed SSL, http→https redirect | [→](#-ssl-certificate) |
| 6 | Сбор логов контейнеров в файлы на VM-app | Container log collection to files on VM-app | [→](#-log-collection) |
| 7 | Мониторинг ресурсов VM (CPU, RAM, диск, сеть) | VM resource monitoring (CPU, RAM, disk, network) | [→](#-system-monitoring) |
| 8 | MongoDB ReplicaSet (3 ноды) + switchover мастера | MongoDB ReplicaSet (3 nodes) + master switchover | [→](#-mongodb-replicaset) |
| 9 | Firewalld: ограничение доступа по портам и IP | Firewalld: port and IP-based access control | [→](#-firewall) |

---

## 📸 Скриншоты / Screenshots

### 🐳 Docker & Reaction Commerce

Запущенные контейнеры и статистика потребления ресурсов:

![docker stats](screenshots/02-docker-stats.png)

Логи контейнера `reaction-api-1` — успешный старт GraphQL сервера:

![docker logs](screenshots/03-docker-logs.png)

Reaction Commerce Admin — вход выполнен под `admin@example.com`:

![reaction admin](screenshots/08-reaction-admin.png)

---

### 🔒 SSL Certificate

Самоподписанный SSL-сертификат, выданный `localhost`, организация `DevOps`, срок действия 1 год:

![ssl cert](screenshots/09-ssl-certificate.png)

---

### 📦 MongoDB

Кастомный Docker-образ MongoDB v4.2.25, запуск контейнера и просмотр баз данных:

![mongodb custom image](screenshots/07-mongodb-custom-image.png)

---

### 🔁 MongoDB ReplicaSet

**До переключения мастера** — `192.168.10.1` является PRIMARY:

![replicaset before](screenshots/05-replicaset-before.png)

**После переключения мастера** — PRIMARY сменился на `192.168.10.2`:

![replicaset after](screenshots/06-replicaset-after.png)

---

### 📋 Log Collection

Логи всех контейнеров собраны в файлы в директории `~/logs/` на VM-app:

![log collection](screenshots/10-log-collection.png)

---

### 📊 System Monitoring

Мониторинг процессов (`top`), оперативной памяти (`free -h`) и дискового пространства (`df -h`):

![top](screenshots/11-top-monitoring.png)
![free df](screenshots/12-memory-disk.png)

Сетевые интерфейсы и статистика трафика (`ip -s link show`):

![network](screenshots/01-network-interfaces.png)

---

### 🔥 Firewall

Правила `firewalld` на VM-www-db: разрешены только `http`, `https`, `ssh` и порт `27017` для внутренней подсети `192.168.0.0/16`:

![firewall](screenshots/04-firewall-rules.png)

---

## 🛠️ Стек технологий / Tech Stack

- **OS:** AlmaLinux 8 (CentOS-compatible)
- **Virtualization:** VirtualBox
- **Containers:** Docker Engine, Docker Compose
- **Web:** Nginx (reverse proxy, SSL termination)
- **Database:** MongoDB 4.2 (ReplicaSet, 3 nodes)
- **App:** Reaction Commerce v4.0
- **Security:** firewalld, self-signed SSL (openssl)
- **Monitoring:** top, free, df, ip

---

## 🚀 Как воспроизвести / How to Reproduce

**RU:** Полная инструкция по воспроизведению стенда доступна в [SETUP.md](SETUP.md) *(в разработке)*.

**EN:** Full reproduction guide is available in [SETUP.md](SETUP.md) *(coming soon)*.
