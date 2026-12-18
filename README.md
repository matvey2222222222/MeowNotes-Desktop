<div align="center">

<img src="assets/meownotes.ico" alt="MeowNotes" width="120" height="120">

# MeowNotes

**Умный блокнот с напоминаниями — часть экосистемы MeowSoftware Office**

[![Version](https://img.shields.io/badge/version-1.0.0-7719AA?style=for-the-badge&logo=gitbook&logoColor=white)](https://github.com/matvey2222222222/MeowNotes-Desktop/releases)
[![License](https://img.shields.io/badge/license-Proprietary-D13438?style=for-the-badge&logo=shield&logoColor=white)](#лицензия)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/matvey2222222222/MeowNotes-Desktop/releases)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PyQt6](https://img.shields.io/badge/PyQt-6-41CD52?style=for-the-badge&logo=qt&logoColor=white)](https://www.riverbankcomputing.com/software/pyqt/)

<br>

[![Downloads](https://img.shields.io/github/downloads/matvey2222222222/MeowNotes-Desktop/total?style=for-the-badge&logo=icloud&logoColor=white&color=00B294)](https://github.com/matvey2222222222/MeowNotes-Desktop/releases)
[![Stars](https://img.shields.io/github/stars/matvey2222222222/MeowNotes-Desktop?style=for-the-badge&logo=github&logoColor=white&color=FF8C00)](https://github.com/matvey2222222222/MeowNotes-Desktop)
[![Release](https://img.shields.io/github/v/release/matvey2222222222/MeowNotes-Desktop?style=for-the-badge&logo=githubactions&logoColor=white&color=7719AA)](https://github.com/matvey2222222222/MeowNotes-Desktop/releases/latest)
[![Last Commit](https://img.shields.io/github/last-commit/matvey2222222222/MeowNotes-Desktop?style=for-the-badge&logo=git&logoColor=white&color=C239B3)](https://github.com/matvey2222222222/MeowNotes-Desktop/commits)
[![Repo Size](https://img.shields.io/github/repo-size/matvey2222222222/MeowNotes-Desktop?style=for-the-badge&logo=files&logoColor=white&color=881798)](https://github.com/matvey2222222222/MeowNotes-Desktop)

</div>

---

## О приложении

**MeowNotes** — настольный блокнот для Windows в духе Microsoft OneNote, но легче и быстрее.  
Создавайте группы, оформляйте их своими цветами, ведите заметки и ставьте напоминания — они придут как нативные уведомления Windows, даже если окно закрыто (приложение живёт в системном трее).

Является частью экосистемы **MeowSoftware Office**.  
Разработчик: **matvey2222222222** · Команда: **MeowSoftware**.

---

## Возможности

| | |
|---|---|
| **Группы с цветом** | Создавайте группы, назначайте цвет из палитры или выбирайте свой |
| **Заметки с превью** | Двухстрочный список: заголовок + превью текста |
| **Точные напоминания** | Срабатывают в заданную секунду — без задержек |
| **Нативные тосты Windows** | Уведомления как у Steam / Telegram — через `winotify` |
| **Работа в трее** | Закрыл окно — приложение живо, напоминания идут |
| **Светлая и тёмная тема** | Переключение одной кнопкой или `Ctrl+Shift+T` |
| **SVG-иконки** | Только векторные иконки — резко на любом DPI |
| **Автосохранение** | Каждое нажатие клавиши сохраняется в `%USERPROFILE%\.meownotes.json` |
| **Горячие клавиши** | `Ctrl+N`, `Ctrl+Shift+N`, `Ctrl+Shift+T` |
| **Установщик на русском и английском** | Выбор языка, пути установки, ярлыков |

---

## Горячие клавиши

| Клавиши | Действие |
|---|---|
| `Ctrl+N` | Новая заметка |
| `Ctrl+Shift+N` | Новая группа |
| `Ctrl+Shift+T` | Переключить тему |

---

## Как работают напоминания

1. Откройте заметку → нажмите кнопку с колокольчиком.
2. Выберите дату и время (или нажмите быструю кнопку).
3. Нажмите «Сохранить».

В нужный момент:
- Если окно открыто — всплывёт **нативный Windows-тост**.
- Если окно свёрнуто в трей — тост всё равно придёт.
- Если приложение было закрыто — напоминание сработает при следующем запуске (пропущенные проверяются автоматически).
