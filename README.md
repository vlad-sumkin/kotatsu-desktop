<div align="center">

# 📚 Kotatsu Desktop

**Нативный сверхбыстрый клиент для чтения манги, манхвы и вебтунов на Windows и Linux**  
*Десктопный компаньон с полной синхронизацией с Android-приложением [Kotatsu-Redo](https://github.com/Kotatsu-Redo/Kotatsu-Redo)*

[![Русский](https://img.shields.io/badge/Язык-Русский%20(по%20умолчанию)-2ea44f?style=for-the-badge)](./README.md)
[![English](https://img.shields.io/badge/Language-English-1f6feb?style=for-the-badge)](./README.en.md)

[![Windows](https://img.shields.io/badge/Windows-x86__64-0078d4?style=flat-square&logo=windows&logoColor=white)](#-установка)
[![Ubuntu](https://img.shields.io/badge/Ubuntu%20%2F%20Debian-.deb%20amd64-e95420?style=flat-square&logo=ubuntu&logoColor=white)](#-установка)
[![Arch Linux](https://img.shields.io/badge/Arch%20%2F%20CachyOS-.pkg.tar.zst-1793d1?style=flat-square&logo=archlinux&logoColor=white)](#-установка)
[![Sync](https://img.shields.io/badge/Kotatsu--Redo-Sync%20Compatible-7c3aed?style=flat-square)](#синхронизация)
[![License](https://img.shields.io/badge/License-GPLv3-blue?style=flat-square)](./LICENSE)

[Скачать релиз](https://github.com/vlad-sumkin/kotatsu-desktop/releases) • [Возможности](#-ключевые-возможности) • [Источники](#-встроенные-источники) • [Установка](#-установка) • [Горячие клавиши](#-горячие-клавиши)

</div>

---

> 📦 Исходный код временно закрыт: в репозитории публикуются только готовые скомпилированные релизы и документация.

## ✨ Ключевые возможности

- ⚡ **Нативная производительность** — мгновенный запуск, плавная прокрутка и малое потребление памяти без Electron и браузерных движков.
- 🔄 **Полная синхронизация с [Kotatsu-Redo](https://github.com/Kotatsu-Redo/Kotatsu-Redo)** — избранное, категории, история и прогресс синхронизируются с `sync.kotatsuredo.app` (или своим сервером).
- ☁️ **Резервное копирование Google Drive (`.bk.zip`)** — совместимость с бэкапами Android-приложения через `rclone`.
- 📖 **Читалка для манги и вебтунов** — непрерывная лента (с предзагрузкой следующей главы и автонарезкой длинных полос), постраничные режимы, зум, цветовой фильтр и автоскрытие курсора и панелей HUD.
- ⇄ **Миграция и глобальный поиск** — точный поиск тайтла (EN/RU) по всем источникам с отображением числа глав и переносом категории и прогресса чтения.
- 🎨 **Темы Material You + Noctalia** — 11 цветовых схем, светлая/тёмная/AMOLED-чёрная темы, масштабирование шрифта и интерфейс на русском и английском языках.
- 🔔 **Уведомления и оффлайн-загрузки** — проверка новых глав и сохранение в `.cbz` или папки с картинками; дисковый кэш автоматически ограничен `1 ГБ`.

---

## 📦 Установка

Скачайте нужный пакет на странице [**Releases (`v0.2.1`)**](https://github.com/vlad-sumkin/kotatsu-desktop/releases):

### Windows (`x86_64`)
1. Скачайте **`kotatsu-desktop-v0.2.1-windows-x86_64.zip`**.
2. Распакуйте архив в удобную папку и запустите **`kotatsu-desktop.exe`**.

### Ubuntu / Debian / Linux Mint (`amd64 .deb`)
```bash
sudo apt install ./kotatsu-desktop_0.2.1_amd64.deb
```
*(Поддержка Ubuntu 22.04 LTS / 24.04+ и Debian 12+; все системные зависимости подтянутся автоматически.)*

### Arch Linux / CachyOS / EndeavourOS (`.pkg.tar.zst`)
```bash
sudo pacman -U kotatsu-desktop-0.2.1-1-x86_64.pkg.tar.zst
```

### Универсальный архив для любого Linux (`.tar.gz`)
```bash
tar -xzf kotatsu-desktop-v0.2.1-linux-x86_64.tar.gz
cd kotatsu-desktop-v0.2.1-linux-x86_64
./install.sh
```
Устанавливает бинарник в `~/.local/bin/kotatsu-desktop`, ярлык `.desktop` и иконку `512×512`.

### Опциональные зависимости (Linux)
- `webkit2gtk-4.1` + `python-gobject` (на Ubuntu: `gir1.2-webkit2-4.1 python3-gi`) — встроенное окно входа для закрытых и 18+ источников;
- `rclone` — ручная синхронизация `.bk.zip` с Google Drive;
- `libnotify` (`notify-send`) — уведомления о новых главах.

---

## 🌐 Встроенные источники (23)

| Категория | Источники |
| :--- | :--- |
| **Основные каталоги** | `MangaLib`, `ReManga`, `Senkuro`, `MangaBuff`, `Desu`, `TomiloLib`, `WaManga`, `MangaChan`, `MangaOneLove` |
| **Семейство Grouple** | `ReadManga`, `Usagi`, `MintManga`, `SelfManga`, `SeiManga` |
| **Комиксы и прочее** | `Com-X`, `XComic (Russian)`, `Twokinds на русском`, `SlashLib`, **Локальные файлы (`.cbz` / `.zip`)** |
| **Источники 18+ (откл. по умолчанию)** | `HentaiLib (18+)`, `AllHentai (18+)`, `YaoiChan (18+)`, `Nude-Moon (18+)` |

---

## ⌨️ Горячие клавиши

| Клавиша | Действие в читалке |
| :--- | :--- |
| `Esc` / `Backspace` | Выход из читалки (с сохранением прогресса для избранного) |
| `←` / `→` или `A` / `D` | Предыдущая / следующая страница |
| `↑` / `↓` или `W` / `S` | Прокрутка вверх / вниз |
| `Ctrl + Колесо` / `+` `-` `0` | Масштаб / сброс масштаба |
| `F11` | Полноэкранный режим |

---

## 📜 Лицензия и дисклеймер

- Совместим по протоколу синхронизации с [**Kotatsu-Redo**](https://github.com/Kotatsu-Redo/Kotatsu-Redo).
- Лицензия **GNU GPLv3** ([`LICENSE`](./LICENSE)).
- Приложение является агрегатором и не хранит/не распространяет контент; все права принадлежат их правообладателям.
