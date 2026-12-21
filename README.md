<div align="center">

<img src="assets/meownotes.ico" alt="MeowNotes" width="120" height="120">

# MeowNotes

**Умный блокнот с напоминаниями — часть экосистемы MeowSoftware Office**

[![Version](https://img.shields.io/badge/version-1.1.0-7719AA?style=for-the-badge&logo=gitbook&logoColor=white)](https://github.com/matvey2222222222/MeowNotes-Desktop/releases)
[![License](https://img.shields.io/badge/license-Proprietary-D13438?style=for-the-badge&logo=shield&logoColor=white)](https://github.com/matvey2222222222/MeowNotes-Desktop/blob/main/LICENSE.txt)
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

**MeowNotes** — настольный блокнот для Windows: лёгкий, быстрый и удобный.  
Создавайте группы, оформляйте их своими цветами, форматируйте текст, отмечайте важные заметки и ставьте напоминания — они придут как нативные уведомления Windows, даже если окно закрыто (приложение живёт в системном трее).

Является частью экосистемы **MeowSoftware Office**.  
Разработчик: **matvey2222222222** · Команда: **MeowSoftware**.

---

## Возможности

| | |
|---|---|
| **Группы с цветом** | Создавайте группы, назначайте цвет из палитры или выбирайте свой |
| **Заметки с превью** | Двухстрочный список: заголовок + превью текста |
| **Форматирование текста** | Жирный, курсив, подчёркнутый, цвет шрифта (палитра + свой цвет) |
| **Важные заметки** | Отметка звездой — заметка поднимается наверх списка |
| **Точные напоминания** | Срабатывают в заданную секунду — без задержек |
| **Повтор напоминаний** | Каждый час / день / неделю / месяц — автоперенос на следующий срок |
| **Нативные тосты Windows** | Уведомления как у Steam / Telegram — через `winotify` |
| **Работа в трее** | Закрыл окно — приложение живо, напоминания идут |
| **Светлая и тёмная тема** | Переключение одной кнопкой или `Ctrl+Shift+T` |
| **SVG-иконки** | Только векторные иконки — резко на любом DPI |
| **Автосохранение** | Каждое нажатие клавиши сохраняется в `%USERPROFILE%\.meownotes.json` |
| **Горячие клавиши** | `Ctrl+N`, `Ctrl+Shift+N`, `Ctrl+Shift+T`, `Ctrl+B/I/U` |
| **Установщик на русском и английском** | Выбор языка, пути установки, ярлыков |

---

## Что нового в 1.1.0

- **Форматирование текста** — панель `B / I / U / A` в редакторе. Поддерживается жирный, курсив, подчёркивание и цвет шрифта (10 быстрых цветов + выбор любого через диалог). Форматирование сохраняется в HTML и переносится между запусками.
- **Повтор напоминаний** — в диалоге напоминания появились чипы: *Без повтора*, *Каждый час*, *Каждый день*, *Каждую неделю*, *Каждый месяц*. После срабатывания повторяющееся напоминание автоматически переносится на следующий срок.
- **Важные заметки** — кнопка «В важные» со звездой в редакторе и пункт в контекстном меню списка. Важные заметки помечаются золотой звездой и всегда находятся вверху списка.

---

## Горячие клавиши

| Клавиши | Действие |
|---|---|
| `Ctrl+N` | Новая заметка |
| `Ctrl+Shift+N` | Новая группа |
| `Ctrl+Shift+T` | Переключить тему |
| `Ctrl+B` | Жирный |
| `Ctrl+I` | Курсив |
| `Ctrl+U` | Подчёркнутый |

---

## Как работают напоминания

1. Откройте заметку → нажмите кнопку с колокольчиком.
2. Выберите дату, время и режим повтора (если нужен).
3. Нажмите «Сохранить».

В нужный момент:
- Если окно открыто — всплывёт **нативный Windows-тост**.
- Если окно свёрнуто в трей — тост всё равно придёт.
- Если приложение было закрыто — напоминание сработает при следующем запуске (пропущенные проверяются автоматически).
- Если включён **повтор** — напоминание сработает снова через указанный период.

### Почему тост — это настоящее уведомление Windows

Используется библиотека `winotify`, которая шлёт уведомления через Windows Toast API. Они появляются справа внизу, сохраняются в **Центре уведомлений** и не исчезают через пару секунд — точно как у Steam, Telegram или Slack.

Если `winotify` недоступен, сработает фолбэк через `QSystemTrayIcon.showMessage()` — на Windows 10/11 это тоже нативный тост.

---

## Хранение данных

Заметки и настройки — в `%USERPROFILE%\.meownotes.json` (один JSON-файл, читаемый глазами). При удалении приложения файл **сохраняется** — заметки не пропадут при переустановке.

---

<div align="center">

**MeowNotes 1.1.0** · часть экосистемы **MeowSoftware Office**

Разработчик: **matvey2222222222** · Команда: **MeowSoftware**

[Репозиторий](https://github.com/matvey2222222222/MeowNotes-Desktop) · [Releases](https://github.com/matvey2222222222/MeowNotes-Desktop/releases)

</div>
