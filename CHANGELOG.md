# BLACK for PSP

[English](README.md) · [Русский](README.ru.md) · [Gameplay / Геймплей](Gallery.md)


## [BLACK PSP 1.1 · PAKStudio 0.3.0](https://github.com/sldrug/BLACK-PSP/releases/tag/v1.1)

[Upgrade / Обновление](Update.md)

**First launch and cutscenes**

- Choose English, Russian, Czech, Polish, Ukrainian, Spanish or German at first launch. The game remembers your choice.
- Next, choose a control layout. Classic uses the stick to move and the face buttons to look around. Swapped reverses those roles. Both layouts are saved, so you can start each mission without another prompt.
- You can change the language and controls in Options from the main menu or while paused.
- Story cutscenes now have optional subtitles. You can turn them on or off in Options or the pause menu. The original audio stays intact.
- The first time you can use a grenade or suppressor, the game pauses for a short animated tip. Press × or START to resume. Hold L and tap D-pad Right to throw a grenade. Use L + SELECT to fit or remove a compatible suppressor.

**Weapons**

- Hold L on the Walther 2000 to zoom in at 2×. Tap SELECT to switch between 2× and 5×. The scope lowers while the bolt cycles and returns to your chosen zoom if you keep holding L.
- Hold R for sustained automatic fire with the P90.
- RPG rockets hold their course and M203 grenades follow an arc. Impacts cause a single explosion without extra bullet damage.
- The M203 loads the next round during the firing cycle. The duplicate reload animation is gone.

**Campaign and graphics**

- Newly loaded characters, weapons and shadows fade in together. Turning the camera no longer restarts the fade.
- Reduced flicker on warehouse walls and pier signs in the Shipyard and on the masonry at the Mission 3 gate. Fixed lighting along wall seams.
- Optimized rendering in normal and scoped views while keeping nearby detail.
- Fixed a problem reading mission events in Treneska.

**Первый запуск и ролики**

- При первом запуске выберите язык меню. Доступны английский, русский, чешский, польский, украинский, испанский и немецкий. Выбор сохраняется.
- Сразу после языка выберите схему управления. В классической схеме стик отвечает за движение, кнопки справа за обзор. В альтернативной они меняются местами. Игра запомнит даже выбор стандартной схемы. Перед миссиями этот экран больше не появляется.
- Сменить язык или управление можно в настройках главного меню и на паузе.
- В сюжетных роликах появились переводные субтитры. Их можно отключить в настройках или на паузе. Озвучка осталась оригинальной.
- При первом знакомстве с гранатой и глушителем игра ставится на паузу и показывает короткую анимацию. Нажмите × или START, чтобы продолжить. Для броска удерживайте L и нажмите → на крестовине. Для установки или снятия совместимого глушителя нажмите L + SELECT.

**Оружие**

- У Walther 2000 удерживайте L для увеличения 2×. Нажмите SELECT, чтобы переключаться между 2× и 5×. После выстрела прицел опускается на время работы затвора. Если продолжать удерживать L, выбранное увеличение вернётся.
- P90 ведёт непрерывный автоматический огонь при удержании R.
- У РПГ и M203 появился полёт снаряда. Ракета сохраняет курс, граната летит по дуге. При попадании происходит один взрыв без дополнительного пулевого урона.
- M203 загружает следующую гранату прямо во время цикла выстрела. Убрана повторная анимация зарядки.

**Кампания и графика**

- Новые бойцы, их оружие и тени появляются плавнее. Поворот камеры не запускает этот эффект заново.
- Уменьшено мерцание стен в ангарах Верфи, вывесок у причала и кладки у ворот в третьей миссии. Исправлено освещение на стыках стен.
- Оптимизирована отрисовка при обычном обзоре и через оптику. Детализация вблизи сохранена.
- Исправлено чтение данных событий в Тренеске.

## [PAKStudio 0.2.7 · BLACK PSP 1.0](https://github.com/sldrug/BLACK-PSP/releases/tag/v1.0.3)

- Fixed `Resource mismatch hud` at 90%. Label rendering no longer depends on Windows fonts.
- **View log**, **Cancel** and **Build again** work after dismissing the update window. Logs open inside PAKStudio.
- Исправлена остановка на 90% с ошибкой `Resource mismatch hud`. Системные шрифты больше не влияют на сборку.
- После закрытия окна обновлений снова доступны журнал, отмена и повторная сборка. Журнал открывается в PAKStudio.

## [PAKStudio 0.2.6 · BLACK PSP 1.0](https://github.com/sldrug/BLACK-PSP/releases/tag/v1.0.2)

- Fixed `Resource mismatch vertices` and `Resource mismatch cards` at 90%. Existing installations need no changes.
- PAKStudio now shows verified updates in the center of the window at startup. Choose **Later** to keep working.
- Исправлены ошибки `Resource mismatch vertices` и `Resource mismatch cards` на 90%. Если игра уже запускается, пересобирать её не нужно.
- При запуске PAKStudio уведомление о проверенной новой версии появляется в центре окна. Установку можно отложить.

## [PAKStudio 0.2.5 · BLACK PSP 1.0](https://github.com/sldrug/BLACK-PSP/releases/tag/v1.0.1)

- Fixed a Windows build failure that reported `Resource mismatch rig50_models` on some CPUs. Weapon animations now use a separate process with consistent math settings. Integrity checks remain enabled.
- Исправлена остановка сборки на некоторых ПК при проверке анимаций оружия. Версия игры осталась 1.0. Если игра уже работает, её можно не пересобирать.
- Keep `EBOOT.PBP` and `FPGUNS.PAK` together when updating. При обновлении берите оба файла из одной сборки.

## 1.0 · PAKStudio 0.2.4

- Eight campaign missions, four difficulties and two layouts for the PSP’s single analog stick.
- ARMORY now follows the recorded loop points. Press × to replay a motion or L and R to step through it.
- Reworked hand movement between keyframes. An orange silhouette shows which weapon is being equipped.
- Added magazine, cartridge and action sounds during reloads and a low-frequency layer to gunfire.
- Windows x64 converter with English and Russian interfaces. Choose a PSP folder or a ZIP as output.
- PAKStudio checks for signed updates at startup. Install with one click or disable automatic checks in Updates. Existing installations are checked before a game upgrade.

### Upgrading from a test version

Keep your original BLACK USA PS2 image. Back up the entire BLACKPSP folder on your PC. Rebuild with the converter from this release. Copy all eight generated files together and leave your saves in place. Earlier test versions of PAKStudio need this first download to enable in-app updates.

Read [Known issues](KNOWN-ISSUES.md) before reporting a problem. Thanks to everyone testing on PSP hardware and sharing results.
