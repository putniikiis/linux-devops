# Observability Stack

> Автоматизация FS, генерация и анализ nginx-логов, установка Prometheus + node_exporter + Grafana, custom metrics.

**Результат:** GoAccess HTML · Prometheus 2.32 · Grafana 9.4 · экспорт метрик каждые 3 сек

[![Bash](https://img.shields.io/badge/Bash-shell-green)]()
[![Stack](https://img.shields.io/badge/stack-Prometheus%20%7C%20Grafana-orange)]()

---

## О проекте

Девять частей: генерация файловой системы, синтетические nginx-логи, их анализ, установка мониторинга и экспорт кастомных метрик.

---

## Структура `src/`

```
src/
├── 01/  main.sh, gen.sh              # Фиксированная генерация FS
├── 02/  main.sh, gen.sh, logger.log  # Случайная генерация FS
├── 03/  main.sh                      # Удаление (3 режима)
├── 04/  main.sh, gen.sh, access*.log # Nginx combined logs
├── 05/  main.sh, access1.log        # Анализ логов (awk)
├── 06/  main.sh, index.html          # GoAccess HTML-отчёт
├── 07/  main.sh                      # Prometheus + node_exporter + Grafana
├── 08/  node-exporter-dashboard.json  # Grafana dashboard
└── 09/  main.sh, metrics.html         # Кастомные метрики
```

---

## Части задания

### Part 01–03 — Файловая система

| Part | Скрипт | Описание |
|------|--------|----------|
| **01** | `01/main.sh` | 6 аргументов: путь, число папок, буквы, число файлов, `name.ext`, размер `Nkb` |
| **02** | `02/main.sh` | 3 аргумента: случайные пути и количества под `/home` |
| **03** | `03/main.sh` | Удаление: (1) по `logger.log`, (2) по дате, (3) по маске имени |

Остановка при свободном месте < ~1 GB. Логирование в `logger.log`.

### Part 04–06 — Логи Nginx

| Part | Описание |
|------|----------|
| **04** | Генерация 5 access-логов: IP, HTTP-методы, статусы, URL, User-Agent |
| **05** | Анализ `access1.log`: сортировка по статусу, уникальные IP, ошибки |
| **06** | `goaccess` → HTML-отчёт `index.html` |

```bash
cd src/04/ && ./main.sh
cd src/05/ && ./main.sh
cd src/06/ && ./main.sh
```

### Part 07–09 — Observability

| Part | Компонент | Версия |
|------|-----------|--------|
| **07** | Prometheus | 2.32.1 |
| **07** | node_exporter | 1.3.1 |
| **07** | Grafana | 9.4.3 |
| **08** | Dashboard JSON | node_exporter quickstart |
| **09** | Custom metrics | `cpu_used_in_percent`, `free_hd_space_in_bytes`, `free_mem_in_bytes` |

```bash
cd src/07/ && ./main.sh   # установка стека
cd src/09/ && ./main.sh   # метрики каждые 3 сек → metrics.html
```

---

## Архитектура мониторинга (Part 07–09)

```
┌─────────────┐     scrape      ┌──────────────┐
│ node_exporter│ ──────────────►│  Prometheus  │
└─────────────┘                 └──────┬───────┘
                                       │ query
┌─────────────┐     scrape      ┌──────▼───────┐
│  main.sh    │ ──textfile────►│   Grafana    │
│  (Part 09)  │                 │  (port 3000) │
└─────────────┘                 └──────────────┘
```

---

## Примеры запуска

```bash
# Генерация файлов (Part 01)
cd src/01/
./main.sh /tmp/test/ 4 ab 10 file.txt 1kb

# Анализ логов (Part 05)
cd src/05/
./main.sh

# Установка Prometheus + Grafana (Part 07)
cd src/07/
sudo ./main.sh
```

---

## Технологии

| Категория | Инструменты |
|-----------|-------------|
| Скрипты | Bash, `awk`, `find`, `fallocate` |
| Логи | Nginx combined format, GoAccess |
| Мониторинг | Prometheus, node_exporter, Grafana |
| Нагрузка | `stress` |
| Метрики | Prometheus exposition format |
