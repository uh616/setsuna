<div align="center">

<a href="https://6i6.lol/setsuna">
  <img src="assets/banner.png" alt="SETSUNA 刹那 — Obsidian Windows Task Manager" width="100%" />
</a>

<br /><br />

[![Website](https://img.shields.io/badge/6i6.lol-SETSUNA-030303?style=for-the-badge&logoColor=white&labelColor=ff2222)](https://6i6.lol/setsuna)
[![Wiki](https://img.shields.io/badge/WIKI-ДОКУМЕНТАЦИЯ-09090b?style=for-the-badge&logo=gitbook&logoColor=white)](https://6i6.lol/setsuna/wiki)
[![Latest Release](https://img.shields.io/github/v/release/uh616/setsuna?style=for-the-badge&label=VERSION&color=ffffff&labelColor=09090b)](https://github.com/uh616/setsuna/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/uh616/setsuna/total?style=for-the-badge&label=DOWNLOADS&color=ff2222&labelColor=09090b)](https://github.com/uh616/setsuna/releases)
[![Windows](https://img.shields.io/badge/WINDOWS-10%20%2F%2011%20x64-09090b?style=for-the-badge&logo=windows11&logoColor=white)](https://6i6.lol/setsuna)

<br />

<h3>
  <a href="https://6i6.lol/setsuna/SETSUNA.exe">⬇ Скачать SETSUNA.exe (6i6.lol CDN)</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/uh616/setsuna/releases/latest">GitHub Releases</a>
  &nbsp;·&nbsp;
  <a href="https://6i6.lol/setsuna/wiki">Полная Wiki</a>
  &nbsp;·&nbsp;
  <a href="https://t.me/solnechniyre6enok">Telegram</a>
</h3>

</div>

---

## Обзор / Preview

<div align="center">
  <img src="assets/preview-pulse.png" alt="SETSUNA Pulse Interface" width="100%" />
</div>

<br />

**SETSUNA (刹那 — «мгновение»)** — быстрый обсидиановый диспетчер задач и центр аппаратной телеметрии для **Windows 10 / 11 (x64)**.  
Один портативный файл **`SETSUNA.exe`** (~5.5 МБ), мгновенное пробуждение из трея за **`<30 мс`**, автообновления напрямую с `6i6.lol` (с проверкой SHA-256) и **0% облачной телеметрии**.

---

## Ключевые модули / Architecture

<div align="center">
  <img src="assets/highlights.png" alt="SETSUNA 6 Core Modules" width="100%" />
</div>

---

## SETSUNA против стандартного Диспетчера задач Windows

| Возможность | SETSUNA 刹那 | Windows Task Manager |
| :--- | :---: | :---: |
| Мгновенный запуск из трея (`<30 мс`) + живая мини-иконка CPU/RAM | **✓** | — |
| 30-дневная история нагрузки в локальной SQLite с топом процессов по минутам | **✓** | — *(60 сек)* |
| Температура, ватты, вентиляторы, частоты, VRAM и NVENC/NVDEC (NVIDIA NVML) | **✓** | — |
| Компактная тепловая карта гибридных ядер CPU (`P-Cores` / `E-Cores`) | **✓** | — |
| Умная расшифровка скриптов (`python · script.py`, `ffmpeg · h264_nvenc`) | **✓** | — |
| 4 вида процессов: Группы, Дерево, 60 FPS Список и карта **Treemap** | **✓** | — |
| Заморозка процесса (`NtSuspendProcess`), пресеты P/E-ядер и SHA-256 хеш | **✓** | — |
| Разблокировка занятых файлов и папок через **Drag & Drop** | **✓** | — |
| Поиск по портам (`:8080`) и сброс активных TCP-соединений | **✓** | — |
| Быстрое спасение в 1 клик: Standby RAM, звук Windows, Explorer, DNS | **✓** | — |
| Плавающий HUD телеметрии поверх игр и окон (`Ctrl + Shift + M`) | **✓** | — |
| Полная автозагрузка Windows (все 7 источников, включая 32-bit и Store UWP) | **✓** | ✓ |
| Замена встроенного Диспетчера задач (`ПКМ` + `Ctrl+Shift+Esc`) с откатом в 1 клик | **✓** | — |
| Автообновления с `6i6.lol` + опциональный локальный MCP-сервер для ИИ (`--mcp`) | **✓** | — |

---

## Быстрый старт / Quick Start

1. Скачайте **`SETSUNA.exe`** со страницы **[6i6.lol/setsuna](https://6i6.lol/setsuna)** или из **[Releases](https://github.com/uh616/setsuna/releases/latest)**.
2. Положите файл в удобную постоянную папку (например `C:\Tools\SETSUNA\`) и запустите.
3. *(Опционально)* Откройте вкладку **«Система → Запуск и Интеграция»** и включите тумблер **«Заменить системный Диспетчер задач Windows (IFEO)»** — после этого правый клик по панели задач → «Диспетчер задач» и `Ctrl + Shift + Esc` будут мгновенно открывать SETSUNA (откат в 1 клик тем же тумблером).

> **Windows SmartScreen:** поскольку SETSUNA — независимая сборка без платного коммерческого EV-сертификата, при первом запуске Windows может показать синее окно предупреждения. Нажмите **«Подробнее» → «Выполнить в любом случае»**. Контрольная сумма SHA-256 каждого релиза публикуется на [6i6.lol/setsuna](https://6i6.lol/setsuna) и в описании релиза.

---

## Горячие клавиши / Shortcuts

| Комбинация | Действие |
| :--- | :--- |
| **`Ctrl + Shift + Esc`** | Мгновенно открыть SETSUNA *(при включённой замене Task Manager)* |
| **`Ctrl + Shift + M`** | Показать / скрыть плавающий HUD телеметрии поверх игр и окон |
| **`Ctrl + K`** | Мгновенный переход к поиску процессов |
| **`Esc`** | Закрыть Инспектор процесса или диалог |

---

## Ссылки / Links

- **Официальная страница и скачивание:** [https://6i6.lol/setsuna](https://6i6.lol/setsuna)
- **Полная документация (Wiki):** [https://6i6.lol/setsuna/wiki](https://6i6.lol/setsuna/wiki)
- **Telegram канал автора:** [t.me/solnechniyre6enok](https://t.me/solnechniyre6enok)
- **Баг-репорты и идеи:** [GitHub Issues](https://github.com/uh616/setsuna/issues)

---

<div align="center">
  <sub>© 2026 SETSUNA 刹那 · Made by <a href="https://6i6.lol">6i6.lol</a></sub>
</div>
