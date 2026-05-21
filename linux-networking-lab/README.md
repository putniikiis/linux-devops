# Linux Networking Lab

> Настроил сеть на 5 VM: статическая маршрутизация, iptables, DHCP, NAT, Apache, SSH port forwarding.

**Результат:** отчёт `src/Linux02.md` · iperf3 · tcpdump/traceroute · ~95 скриншотов

[![OS](https://img.shields.io/badge/OS-Ubuntu%2020.04-orange)]()
[![VMs](https://img.shields.io/badge/VMs-up%20to%205-blue)]()

---

## О проекте

Многоэтапная настройка сети на виртуальных машинах VirtualBox. Отчёт с теорией, конфигурациями и ~95 скриншотами доказательств.

---

## Структура `src/`

```
src/
├── Linux02.md              # Отчёт + текст задания (8 частей)
└── screens/                # 95 скриншотов
    ├── Part1(0-7).png      # ipcalc
    ├── Part2(0-15).png     # Статическая маршрутизация
    ├── Part3(0-1).png      # iperf3
    ├── Part4(0-7).png      # Firewall / iptables
    ├── Part5(0-34).png     # 5-VM топология
    ├── Part6(0-8).png      # DHCP
    ├── Part7(0-13).png     # NAT + Apache
    └── Part8(0-5).png      # SSH-туннели
```

---

## Содержание лабораторной

| Part | Тема | Инструменты |
|------|------|-------------|
| **1** | IP-адресация | `ipcalc` — сети, маски, localhost, публичные/приватные IP |
| **2** | Статическая маршрутизация (2 хоста) | `netplan`, `ip r add`, `ping` |
| **3** | Пропускная способность | `iperf3` |
| **4** | Firewall | `iptables`, deny-first vs allow-first, `nmap` |
| **5** | Сеть из 5 VM | ws11, ws21, ws22, r1, r2 — маршруты, `traceroute`, `tcpdump` |
| **6** | DHCP | `isc-dhcp-server`, `dhcpd.conf`, `dhclient` |
| **7** | NAT | Apache, SNAT/DNAT (порт 8080), `telnet` |
| **8** | SSH-туннели | Local/Remote TCP forwarding |

---

## Топология Part 5

```
                    ┌─────┐
              ┌────►│ r1  │◄────┐
              │     └──┬──┘     │
         ┌────┴──┐     │    ┌───┴────┐
         │ ws11  │     │    │  r2    │
         └───────┘     │    └───┬────┘
                       │   ┌────┴────┐
                       │   │ ws21    │
                       │   │ ws22    │
                       └───┴─────────┘
```

- Статические IP через `netplan`
- IP forwarding: `sysctl`
- Маршруты по умолчанию и статические
- Диагностика: `traceroute`, `tcpdump`, ICMP

---

## Part 4 — Firewall

Два подхода к `iptables`:

| Подход | Логика |
|--------|--------|
| **Deny-first** | Всё запрещено → разрешить SSH, HTTP |
| **Allow-first** | Всё разрешено → запретить ping, ограничить доступ |

Проверка: `nmap`, `ping`, доступ к веб-серверу.

---

## Part 7–8 — NAT и туннели

- **NAT:** Apache на ws22, проброс через r1 (`iptables` SNAT/DNAT)
- **SSH:** Local и Remote port forwarding для доступа к Apache

---

## Как просмотреть отчёт

```bash
less src/Linux02.md
# или открыть в браузере с рендерингом Markdown/HTML
```

Скриншоты: `src/screens/PartN(...).png`

---

## Технологии

| Категория | Инструменты |
|-----------|-------------|
| Виртуализация | VirtualBox, Ubuntu 20.04 |
| IP / маршруты | `ip`, `netplan`, `route`, `traceroute` |
| Диагностика | `ping`, `nmap`, `tcpdump`, `iperf3` |
| Безопасность | `iptables`, SSH |
| Сервисы | `isc-dhcp-server`, Apache2 |
| Туннели | SSH Local/Remote forwarding |
