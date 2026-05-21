# Linux DevOps

> Портфолио: администрирование Linux, bash-автоматизация, сети и observability.

**Стек:** Ubuntu · Bash · netplan · iptables · DHCP · Prometheus · Grafana · GoAccess

---

## Проекты

| Проект | Описание | Навыки |
|--------|----------|--------|
| [**linux-admin-basics**](./linux-admin-basics/) | Установка ОС, пользователи, сеть, SSH, cron, диски, логи | Системное администрирование, документация |
| [**bash-system-monitor**](./bash-system-monitor/) | 5 bash-скриптов: метрики системы, цвета, статистика каталогов | Bash, awk, ANSI, сбор системной информации |
| [**observability-stack**](./observability-stack/) | Генерация FS и nginx-логов, анализ, Prometheus + Grafana | Логи, GoAccess, мониторинг, custom metrics |
| [**linux-networking-lab**](./linux-networking-lab/) | IP, маршрутизация, firewall, 5 VM, DHCP, NAT, SSH-туннели | TCP/IP, iptables, виртуальные сети |

---

## Что показать HR / техлиду

| Проект | Главный результат |
|--------|-------------------|
| linux-admin-basics | Отчёт + скриншоты: полный цикл настройки Linux-сервера |
| bash-system-monitor | Рабочие CLI-скрипты с валидацией и цветным выводом |
| observability-stack | Стек Prometheus / node_exporter / Grafana + анализ логов |
| linux-networking-lab | Схема сети из 5 VM, маршруты, NAT, firewall |

---

## Быстрый старт

```bash
# Системный мониторинг (Part 02)
cd bash-system-monitor/src/02 && ./script.sh

# Observability — установка стека (Part 07)
cd observability-stack/src/07 && sudo ./main.sh

# Отчёты с скриншотами
# linux-admin-basics/src/Linux01.md
# linux-networking-lab/src/Linux02.md
```

---

## Структура репозитория

```
linux-devops/
├── linux-admin-basics/       # отчёт + screens/
├── bash-system-monitor/      # src/01 … src/05
├── observability-stack/      # src/01 … src/09
└── linux-networking-lab/     # отчёт + screens/
```
