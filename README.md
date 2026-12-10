<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.github.io/en/games/hollow-knight-silksong/)

# Hollow Knight: Silksong - Weaver's Tablet Mod Menu v1.0.1 [EN / RU], Cheat Engine Table (.CT) & Act 1 Starter Save

**Weaver's Tablet** (`v1.0.1`, compatible with BepInEx), bilingual **Cheat Engine Table (+18)**, and a **Clean Act 1 Starter Save** verified on Steam build `22479045` (`v1.0.30000`, Unity 6 Mono). Open the overlay with `F1`, `F2`, or gamepad `L3 + R3`, switch `EN / RU` on the fly, use `80%` Steam Deck scaling, and press `Alt+0` to roll back all active toggles. All packages and updates are open to everyone; support on [Boosty](https://boosty.to/cd_tixo) is voluntary.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.github.io/en/games/hollow-knight-silksong/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/hollow-knight-silksong-mod-ru/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/4be8359b-9fcb-4543-857b-d613a5b1bc82)

Included packages:
- **Mod Menu (`HollowKnightSilksong-WeaverTablet-v1.0.1.zip`)**: bilingual `EN / RU` overlay with `80%` Steam Deck / `100%` / `125%` scaling and a BepInEx-compatible loader.
- **Cheat Engine Table (`HollowKnightSilksong-CheatTable-v1.0.zip`, `HollowKnightSilksong_EN_v1.0.CT`, `HollowKnightSilksong_RU_v1.0.CT`)**: +18 dynamic Unity Mono scripts for Cheat Engine `7.5+`.
- **Starter Save (`HollowKnightSilksong-StarterSave-Act1-v1.0.zip`)**: untouched Act 1 opening in Slot 1 (`user1.dat`) with `50,000` Rosaries, `5,000` Shell Shards, `7` Health Masks, and a `12`-segment Silk Spool.

![Weaver's Tablet v1.0 Cover](media/cover_wide_en.png)

## Features

- **Silk Anchor & Runback-Free Boss Retry (`F6` / `Alt+R`)**: pin up to 3 return points right outside any boss arena or platforming gauntlet and reset your attempt in one press with full health masks, Silk Spool, and tool charges, or warp back to your last bench.
- **Boss Mini-HUD**: compact top-right combat bar displaying live boss HP, attempt timer, and hit counter for no-hit practice (stays active even while the overlay is closed).
- **Live Crests & Tools Studio**: interactive Crest & Socket Wheel with native icons, benchless switching across all 9 Crests (including Hunter II and III) and 65 Tools, Red / Blue / Yellow / Skill filters, search, Unlock All, Refill Tools, Infinite Tool Uses, and 3 saved build loadouts.
- **Pharloom Bellway Atlas & 100% Tracker**: 1-click fast travel across 12 Bellway stations, Reveal Full Map & Flea Pins, Unlock Movement Abilities, and live progress bars for Masks, Silk Spool, 27 Lost Fleas, 9 Crests, 65 Tools, 230 Hunter's Journal entries, and 82 Wishes.
- **Combat, Platforming & Backups**: Full Invincibility (`Alt+1`), Prevent Death 1 HP (`Alt+2`), Infinite Silk (`Alt+3`), Quick Bind (`Alt+4`), Needle Damage (`1x / 2x / 3x / 1-Hit`), Run Speed, Infinite Air Jump, Zero-CD Dash, Frost Immunity, Super Lucky Dice, Clear Steel Soul, Rosaries & Shell Shards editor, 3 one-click presets, 3-slot offline save backups, and instant `Alt+0` rollback.
- **Cheat Engine Table (+18)**: Full Invincibility, Prevent Death, One-Hit Kill, Infinite Silk, Quick Silk, Infinite Tools, Benchless Equips, Frost Immunity, Super Lucky Dice, Infinite Air Jump & Air Dash, Run Speed x1.45, Zero Dash Cooldown, +5,000 Rosaries, +1,000 Shell Shards, Max Health +2, Max Silk +3, Needle/Pouch upgrade, and Reveal Map & Movement Unlock.
- **Act 1 Starter Save (`user1.dat`)**: clean Moss Grotto start (`0` bosses defeated, story/quests/map untouched) with `50,000` Rosaries, `5,000` Shell Shards, `7` Health Masks, and a repaired `12`-segment Silk Spool.

## Screenshots

| Needle & Combat (EN) | Interactive Crest & Tool Wheel + Boss Mini-HUD |
| :---: | :---: |
| ![Needle & Combat EN](media/05_combat_en.png) | ![Crest & Tool Wheel](media/02_crests_ru.png) |

| Pharloom Bellway Atlas & 100% Tracker | Steam Deck 80% Scale View |
| :---: | :---: |
| ![Pharloom Atlas & 100%](media/03_atlas_ru.png) | ![Steam Deck 80% Scale](media/06_deck80_en.png) |

## Install

### Mod Menu (Windows)
1. Close Hollow Knight: Silksong.
2. Download `HollowKnightSilksong-WeaverTablet-v1.0.1.zip` from [GitHub Releases](https://github.com/neoru-droid/hollow-knight-silksong-mod-ru/releases/latest).
3. If updating from `v1.0` without BepInEx, remove the old `winhttp.dll` (if you use BepInEx, keep its `winhttp.dll` untouched).
4. Extract `version.dll` and the `SilksongCodex` folder next to `Hollow Knight Silksong.exe`.
5. Launch the game and press `F1` or `F2` (`L3 + R3` on gamepad). To uninstall, remove `version.dll` and `SilksongCodex`.

### Mod Menu (Steam Deck / Linux)
1. Unpack the archive and run `sh install-steamdeck.sh` (automatically removes old v1.0 `winhttp.dll` while preserving BepInEx).
2. Add to Steam Launch Options:
   ```text
   WINEDLLOVERRIDES="version=n,b" %command%
   ```
   With BepInEx installed, use:
   ```text
   WINEDLLOVERRIDES="winhttp,version=n,b" %command%
   ```

### Cheat Engine Table (.CT)
Open `HollowKnightSilksong_EN_v1.0.CT` in Cheat Engine `7.5+`, attach to `Hollow Knight Silksong.exe` after loading a save, and toggle the options you need.

### Starter Save
1. Close Hollow Knight: Silksong and pause Steam Cloud temporarily.
2. Press `Win+R`, enter `%USERPROFILE%\AppData\LocalLow\Team Cherry\Hollow Knight Silksong`, and open your SteamID subfolder (create it if missing, or start and exit a new save once).
3. Back up your `user1.dat`, copy `user1.dat` from `HollowKnightSilksong-StarterSave-Act1-v1.0.zip`, and load Slot 1.

## VirusTotal & SHA-256

| File | Result | SHA-256 | Report |
| :--- | :---: | :--- | :--- |
| `HollowKnightSilksong-WeaverTablet-v1.0.1.zip` | 0 / 59 | `5a3cd87e9841482d1b5664b50b8d5c12f3502d82bc9bfb27af6449fd7bced2cc` | [Open](https://www.virustotal.com/gui/file/5a3cd87e9841482d1b5664b50b8d5c12f3502d82bc9bfb27af6449fd7bced2cc) |
| `SilksongCodex.dll` (inside ZIP) | 0 / 70 | `06b2649a2651efbf899605839c34a928ae39072952606418c8d480266d63a38a` | [Open](https://www.virustotal.com/gui/file/06b2649a2651efbf899605839c34a928ae39072952606418c8d480266d63a38a) |
| `version.dll` (inside ZIP) | 0 / 70 | `39a599e9b7294d65723981620d93b40d57b0cac139e06ea4d6a2f9a6f1dc4a22` | [Open](https://www.virustotal.com/gui/file/39a599e9b7294d65723981620d93b40d57b0cac139e06ea4d6a2f9a6f1dc4a22) |
| `HollowKnightSilksong-CheatTable-v1.0.zip` | 0 / 63 | `339388fbee4fa36993349f55acca031b7e1e5d1ba9cc2031f8afb06e3641012c` | [Open](https://www.virustotal.com/gui/file/339388fbee4fa36993349f55acca031b7e1e5d1ba9cc2031f8afb06e3641012c) |
| `HollowKnightSilksong_EN_v1.0.CT` | 0 / 61 | `2078be366144511225e95a87e4a3c2fbc8ecef7c6af4c3dc0629f1b663648e18` | [Open](https://www.virustotal.com/gui/file/2078be366144511225e95a87e4a3c2fbc8ecef7c6af4c3dc0629f1b663648e18) |
| `HollowKnightSilksong_RU_v1.0.CT` | 0 / 61 | `f217987c01ac23f74adfa59ced0bda4b0bfa2a99741377b90c580d427fd3b2d0` | [Open](https://www.virustotal.com/gui/file/f217987c01ac23f74adfa59ced0bda4b0bfa2a99741377b90c580d427fd3b2d0) |
| `HollowKnightSilksong-StarterSave-Act1-v1.0.zip` | 0 / 63 | `bf308cc599d891f3d676d1042c36c3842090860732d6194f02dba3947ef736a1` | [Open](https://www.virustotal.com/gui/file/bf308cc599d891f3d676d1042c36c3842090860732d6194f02dba3947ef736a1) |

## Links

- [GitHub Releases](https://github.com/neoru-droid/hollow-knight-silksong-mod-ru/releases/latest)
- [Game page with live demo video and screenshots](https://neoru-droid.github.io/en/games/hollow-knight-silksong/)
- [Boosty (voluntary support)](https://boosty.to/cd_tixo)

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# Hollow Knight: Silksong - Мод-меню «Скрижаль Ткача» v1.0.1 [EN / RU], таблица .CT и стартовое сохранение

Сделал для **Hollow Knight: Silksong** окно **«Скрижаль Ткача»** (`v1.0.1`, совместимо с BepInEx), двуязычную таблицу **Cheat Engine (+18)** и **чистое стартовое сохранение Акта 1** (проверено на актуальном билде Steam `22479045`, `v1.0.30000`). Окно открывается по `F1`, `F2` или `L3 + R3` на геймпаде, язык переключается на лету (`RU / EN`), есть масштаб `80%` для Steam Deck и мгновенный откат `Alt+0`. Все файлы открыты сразу для всех, поддержка на [Boosty](https://boosty.to/cd_tixo) добровольная.

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.github.io/games/hollow-knight-silksong/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/hollow-knight-silksong-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/4be8359b-9fcb-4543-857b-d613a5b1bc82) · [Telegram @neoru_droid](https://t.me/neoru_droid)

![Обложка Hollow Knight: Silksong Скрижаль Ткача](media/cover_wide.png)

## Что умеет комплект

- **Шёлковый якорь и тренировка боссов без пробежек (`F6` / `Alt+R`):** можно поставить до 3 точек возврата прямо перед ареной или сложным участком платформинга и в одно нажатие перезапускать попытку с полными масками, шёлком и инструментами, либо вернуться на последнюю скамейку.
- **Мини-HUD босса:** компактная полоска в правом верхнем углу показывает живое HP босса, таймер попытки и счётчик пропущенных ударов (работает и при закрытом окне `F1`).
- **Колесо Знаков и Арсенал Инструментов на лету:** переключение всех 9 Знаков (включая Охотницу II и III) и 65 инструментов с родными иконками прямо в пути без скамейки, фильтры по цветам гнёзд и поиск, открытие и пополнение всего арсенала, бесконечные заряды и 3 пресета билдов.
- **Атлас Фарлума и трекер 100%:** мгновенные переходы к 12 станциям Колокольных путей, раскрытие всей карты и меток блох, открытие навыков движения и живые шкалы прогресса по маскам, катушкам шёлка, 27 блохам, 9 Знакам, 65 инструментам, 230 врагам Журнала охотника и 82 желаниям.
- **Бой, платформинг и бэкапы:** полная неуязвимость (`Alt+1`), защита от смерти 1 HP (`Alt+2`), бесконечный шёлк (`Alt+3`), быстрое связывание (`Alt+4`), урон иглы (`1x / 2x / 3x / 1 удар`), скорость бега, бесконечный прыжок в воздухе, рывок без КД, иммунитет к морозу, везучие кости, снятие Стальной души, редактор Бусин и Осколков панциря, 3 быстрых пресета, 3 слота локального бэкапа сейвов и откат `Alt+0`.
- **Таблица Cheat Engine (+18):** два отдельных файла (`RU` и `EN`) для Cheat Engine `7.5+` с обратимыми Mono-скриптами (неуязвимость, защита от смерти, 1 удар, бесконечный и быстрый шёлк, бесконечные инструменты, смена без скамейки, мороз, кости, воздушные прыжки, скорость, рывок 0 КД, Бусины, Осколки, маски, катушка, заточка иглы, карта и навыки движения).
- **Стартовое сохранение Акта 1 (`user1.dat`):** чистое начало в Мшистом гроте (`0` побеждённых боссов, сюжет, квесты и карта не тронуты), но на счёте `50 000` Бусин, `5 000` Осколков панциря, `7` масок здоровья и целая расширенная катушка шёлка (`12` делений).

## Скриншоты

| Вкладка «Игла и Бой» (RU) | Колесо Знаков, 65 инструментов и мини-HUD босса |
| :---: | :---: |
| ![Игла и Бой](media/01_combat_ru.png) | ![Колесо Знаков и Инструменты](media/02_crests_ru.png) |

| Атлас 12 Колокольных путей и трекер 100% | Якоря, бэкапы сейвов и масштаб 80/100/125% |
| :---: | :---: |
| ![Атлас Фарлума](media/03_atlas_ru.png) | ![Якорь и Сейвы](media/04_saves_ru.png) |

| Таблица Cheat Engine v1.0 (+18) | Стартовое сохранение Акта 1 (Слот 1) |
| :---: | :---: |
| ![Таблица Cheat Engine](media/ce_table_ru_1280x720.png) | ![Стартовое сохранение Акта 1](media/save_slot1_1280x720.png) |

## Установка

### Мод-меню (Windows)
1. Закрой Hollow Knight: Silksong.
2. Скачай `HollowKnightSilksong-WeaverTablet-v1.0.1.zip` из [GitHub Releases](https://github.com/neoru-droid/hollow-knight-silksong-mod-ru/releases/latest).
3. Если обновляешься с `v1.0` без BepInEx, удали старый `winhttp.dll` (если стоит BepInEx, его `winhttp.dll` оставь на месте).
4. Распакуй `version.dll` и папку `SilksongCodex` рядом с `Hollow Knight Silksong.exe`.
5. Запусти игру и нажми `F1` или `F2` (`L3 + R3` на геймпаде). Для удаления просто убери `version.dll` и папку `SilksongCodex`.

### Мод-меню (Steam Deck / Linux)
1. Распакуй архив и запусти `sh install-steamdeck.sh` (скрипт сам уберёт старый `winhttp.dll` от v1.0 и не тронет BepInEx).
2. Добавь в параметры запуска Steam:
   ```text
   WINEDLLOVERRIDES="version=n,b" %command%
   ```
   Если используешь вместе с BepInEx:
   ```text
   WINEDLLOVERRIDES="winhttp,version=n,b" %command%
   ```

### Таблица Cheat Engine (.CT)
Открой `HollowKnightSilksong_RU_v1.0.CT` в Cheat Engine `7.5+`, подключись к процессу `Hollow Knight Silksong.exe` после загрузки сохранения и отмечай нужные галочки.

### Стартовое сохранение
1. Закрой игру и временно отключи Steam Cloud для Hollow Knight: Silksong.
2. Нажми `Win+R`, введи `%USERPROFILE%\AppData\LocalLow\Team Cherry\Hollow Knight Silksong` и нажми Enter (открой подпапку со своим SteamID; если папки ещё нет, создай её или сначала начни и закрой новую игру).
3. Сделай копию своего `user1.dat` и скопируй `user1.dat` из архива (для слотов 2-4 переименуй в `user2.dat`..`user4.dat`).

## Ссылки

- [GitHub Releases](https://github.com/neoru-droid/hollow-knight-silksong-mod-ru/releases/latest)
- [Страница игры с демо-видео и скриншотами](https://neoru-droid.github.io/games/hollow-knight-silksong/)
- [Telegram @neoru_droid (обновления и фиксы под патчи)](https://t.me/neoru_droid)
- [Boosty (добровольная поддержка)](https://boosty.to/cd_tixo)
