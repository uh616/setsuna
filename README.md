<div align="center">

<a href="https://6i6.lol/setsuna">
  <img src="assets/banner.png" alt="SETSUNA 刹那 — Обсидиановый диспетчер задач для Windows" width="100%" />
</a>

<br /><br />

[![Site](https://img.shields.io/badge/6i6.lol-SETSUNA-050506?style=for-the-badge&labelColor=ff2222)](https://6i6.lol/setsuna)
[![Wiki](https://img.shields.io/badge/WIKI-手引書-050506?style=for-the-badge&labelColor=18181d)](https://6i6.lol/setsuna/wiki)
[![Version](https://img.shields.io/github/v/release/uh616/setsuna?style=for-the-badge&label=VERSION&color=ffffff&labelColor=18181d)](https://github.com/uh616/setsuna/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/uh616/setsuna/total?style=for-the-badge&label=DOWNLOADS&color=ff2222&labelColor=18181d)](https://github.com/uh616/setsuna/releases)
[![Windows](https://img.shields.io/badge/WINDOWS-10%20%2F%2011%20x64-050506?style=for-the-badge&logo=windows11&logoColor=white&labelColor=18181d)](https://6i6.lol/setsuna)

<br />

<h3>
  <a href="https://6i6.lol/setsuna/SETSUNA.exe">⬇ Скачать SETSUNA.exe (6i6.lol)</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/uh616/setsuna/releases/latest">GitHub Releases</a>
  &nbsp;·&nbsp;
  <a href="https://6i6.lol/setsuna/wiki">Руководство Wiki</a>
  &nbsp;·&nbsp;
  <a href="https://t.me/solnechniyre6enok">Telegram</a>
</h3>

</div>

---

## 壱 · Интерфейс / Preview

<div align="center">
  <img src="assets/preview-pulse.png" alt="SETSUNA Pulse Interface" width="100%" />
</div>

<br />

**SETSUNA (刹那 — «мгновение»)** — обсидиановый диспетчер задач и центр аппаратной телеметрии нового поколения для **Windows 10 / 11 (x64)**.  
Один портативный файл **`SETSUNA.exe`** (~5.5 МБ), пробуждение из трея за **`<30 мс`**, автообновления напрямую с **[6i6.lol](https://6i6.lol/setsuna)** (с проверкой SHA-256) и **0% облачной телеметрии**.

---

## 弐 · Архитектура / Core Modules

<div align="center">
  <img src="assets/highlights.png" alt="SETSUNA 6 Core Modules" width="100%" />
</div>

---

## 参 · SETSUNA против Windows Task Manager

| Возможность | SETSUNA 刹那 | Windows Task Manager |
| :--- | :---: | :---: |
| Мгновенный запуск из трея (`<30 мс`) + живая мини-иконка CPU/RAM | **● Есть** | — |
| 30-дневная история нагрузки в локальной SQLite с топом процессов по минутам | **● Есть** | — *(60 сек)* |
| Температура, ватты, вентиляторы, частоты, VRAM и NVENC/NVDEC (NVIDIA NVML) | **● Есть** | — |
| Компактная тепловая карта гибридных ядер CPU (`P-Cores` / `E-Cores`) | **● Есть** | — |
| Умная расшифровка скриптов (`python · script.py`, `ffmpeg · h264_nvenc`) | **● Есть** | — |
| 4 вида процессов: Группы, Дерево, 60 FPS Список и визуальная карта **Treemap** | **● Есть** | — |
| Заморозка процесса (`NtSuspendProcess`), пресеты P/E-ядер и SHA-256 хеш | **● Есть** | — |
| Разблокировка занятых файлов и папок через **Drag & Drop** | **● Есть** | — |
| Поиск по портам (`:8080`) и сброс активных TCP-соединений | **● Есть** | — |
| Быстрое спасение в 1 клик: Standby RAM, звук Windows, Explorer, DNS | **● Есть** | — |
| Плавающий HUD телеметрии поверх игр и окон (`Ctrl + Shift + M`) | **● Есть** | — |
| Полная автозагрузка Windows (все 7 источников, включая 32-bit и Store UWP) | **● Есть** | Есть |
| Замена встроенного Диспетчера задач (`ПКМ` + `Ctrl+Shift+Esc`) с откатом в 1 клик | **● Есть** | — |
| Автообновления с `6i6.lol` (SHA-256) + опциональный локальный MCP-сервер (`--mcp`) | **● Есть** | — |

---

## 肆 · Быстрый старт / Quick Start

1. Скачайте **`SETSUNA.exe`** со страницы **[6i6.lol/setsuna](https://6i6.lol/setsuna)** или из **[Releases](https://github.com/uh616/setsuna/releases/latest)**.
2. Положите файл в постоянную папку (например `C:\Tools\SETSUNA\`) и запустите.
3. *(Опционально)* Откройте вкладку **«Система → Запуск и Интеграция»** и включите тумблер **«Заменить системный Диспетчер задач Windows (IFEO)»** — после этого правый клик по панели задач → «Диспетчер задач» и `Ctrl + Shift + Esc` будут мгновенно открывать SETSUNA (откат в 1 клик тем же тумблером).

```text
SHA-256 (v1.0.1): 8fb83c74f16aeb7c2132dafedc3126e0416d3ed18500fba38d074ddae1ce5d4f
```

> **Windows SmartScreen:** поскольку SETSUNA — независимая сборка без платного коммерческого EV-сертификата, при первом запуске Windows может показать предупреждение. Нажмите **«Подробнее» → «Выполнить в любом случае»**. Контрольная сумма SHA-256 каждого релиза публикуется на [6i6.lol/setsuna](https://6i6.lol/setsuna) и в описании релиза.

---

## 伍 · Горячие клавиши / Shortcuts

| Комбинация | Действие |
| :--- | :--- |
| **`Ctrl + Shift + Esc`** | Мгновенно открыть SETSUNA *(при включённой замене Task Manager)* |
| **`Ctrl + Shift + M`** | Показать / скрыть плавающий HUD телеметрии поверх игр и окон |
| **`Ctrl + K`** | Мгновенный переход к поиску процессов |
| **`Esc`** | Закрыть Инспектор процесса или диалог |

---

## 陸 · Ссылки / Links

- **Официальная страница и скачивание:** [https://6i6.lol/setsuna](https://6i6.lol/setsuna)
- **Полная документация (Wiki):** [https://6i6.lol/setsuna/wiki](https://6i6.lol/setsuna/wiki)
- **Telegram канал автора:** [t.me/solnechniyre6enok](https://t.me/solnechniyre6enok)
- **Баг-репорты и идеи:** [GitHub Issues](https://github.com/uh616/setsuna/issues)

---

<div align="center">
  <sub>刹那 · 一瞬の制御 · © 2026 SETSUNA · <a href="https://6i6.lol">6i6.lol</a></sub>
</div>
