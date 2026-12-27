# BLACK for PSP

[English](README.md) · [Русский](README.ru.md) · [Gameplay / Геймплей](Gallery.md)


## [BLACK PSP 1.2.1 · PAKStudio 0.4.1](https://github.com/sldrug/BLACK-PSP/releases/tag/v1.2.1)

- Italian menus, objectives, tutorials and cutscene subtitles. The first briefing has separate captions for each audio track. Existing audio and gameplay are unchanged.
- В меню, заданиях, обучении и субтитрах появился итальянский язык. Для каждой из двух звуковых дорожек первого брифинга предусмотрены свои субтитры. Озвучка и игровой процесс остались прежними.

[Update from 1.2](Update.md#en) · [Как обновиться с 1.2](Update.md#ru)

## [BLACK PSP 1.2 · PAKStudio 0.4.0](https://github.com/sldrug/BLACK-PSP/releases/tag/v1.2)

[Upgrade / Обновление](Update.md) · [Trailer](https://github.com/sldrug/BLACK-PSP/releases/download/v1.2/BLACK-PSP-1.2-Update.mp4) · [Трейлер](https://github.com/sldrug/BLACK-PSP/releases/download/v1.2/BLACK-PSP-1.2-Update-RU.mp4)


### Что изменилось

#### Оружие и управление

- У обычного и серебряного M249 лента и затвор теперь останавливаются после последнего выстрела. При ручном прицеливании игра может показать одного противника у перекрестия детальнее, в том числе в оптике 2× и 5×.

- **M16A2 получила подствольный M203.** Удерживайте **L** и нажмите **→** на крестовине. После трёх выстрелов четвёртое нажатие взводит механизм, пятое снова стреляет. Для огня из винтовки нажмите **R**. С другим оружием **L + →** бросает ручную гранату.
- **Глушитель** можно установить или снять через **L + SELECT** или на паузе. Отпустите L, нажмите **START** и на пункте «Продолжить» нажмите **L**.
- Первая пуля очереди летит в точку прицеливания. Дальше действуют разброс и отдача конкретного оружия. При захвате цели руки и ствол поворачиваются вместе. Автоприцел доступен только от бедра на лёгкой и обычной сложности.
- При удержании **L** увеличение стало слабее, в том числе у РПГ. У Walther 2000 **L + SELECT** переключает 2× и 5×.

#### Изображение, звук и языки

- **Контраст** от −2 до +2 доступен в меню «Настройки → Изображение» и на паузе. По умолчанию 0. Оружие и интерфейс сохраняют свои цвета.
- Теперь видны трассеры своих и встречных выстрелов. В стерео слышно, с какой стороны пролетела пуля. Вспышки освещают стены, бойцов и дым. При попаданиях разлетаются искры, пыль и осколки.
- Обновлены освещение и облака во всех восьми миссиях, тени и блики на 31 модели оружия. При перезарядке фон плавно теряет резкость, руки и прицел остаются в фокусе.
- Уменьшено мерцание стен и потолков при поворотах, металлической обшивки Литейной и дальних конструкций Моста. Целые и разрушенные модели ряда бочек и машин больше не накладываются друг на друга.
- В меню, подсказках и субтитрах роликов теперь восемь языков — **французский**, английский, русский, чешский, польский, украинский, испанский и немецкий. Озвучка осталась оригинальной.

#### Кампания

- На улицах Вебленска появились ручные гранаты. В Тренеске восстановлены ворота КПП и подсказка. Разбейте ворота выстрелом, ударом **L + ↓** или взрывом. Гранаты больше не исчезают при переходе между участками.
- Вернули 336 пропущенных объектов в Тренеске и ещё 315 в шести главах, включая ограждения, машины, больничные койки и ящики. Теперь лучше видно, что преграждает путь. Границы уровней и условия заданий сохранены.
- В Тивлизе и на Мосту патрули перестали возвращаться к пройденным точкам. При тревоге или обнаружении игрока они прерывают маршрут.
- Сокращены паузы при смене оружия. Исправлен сбой загрузки при переходе на Верфь. При ошибке чтения модели оружия игра указывает проблемный файл.

#### Как обновиться с 1.1

1. Скопируйте всю папку `PSP/GAME/BLACKPSP` с карты на ПК. В PAKStudio 0.4.0 заново соберите игру из своего образа BLACK USA для PS2.
2. Выберите **PSP-2000/3000** для 64 МиБ или **PSP-1000 Beta** для 32 МиБ. Скопируйте в прежнюю папку новый `EBOOT.PBP` и все семь файлов PAK. Для PSP-1000 нужен также `RAM32.PAK`. Не смешивайте комплекты.
3. Оставьте сохранения и настройки на месте. В PPSSPP обе ранние сборки 1.2 загрузили профиль 1.1 со всеми восемью пройденными миссиями, статистикой, языком и управлением.

**Ограничения.** На PSP-1000 возможны паузы при чтении карты. Дальние края иногда мерцают, а в тяжёлых боях возможны просадки частоты кадров. В PPSSPP на обоих профилях проверили исправление сбоя с гранатой в Тренеске из версии 1.1. На реальных приставках этот сценарий ещё предстоит проверить.

---

### What changed

#### Weapons and controls

- The belt and bolt now stop cycling after the last shot on both the standard and silver M249. When you aim manually, the game can draw one enemy near the crosshair in more detail, including at 2× and 5× zoom.

- **The M16A2 now has an underbarrel M203.** Hold **L** and tap **D-pad Right**. After three shots, the fourth tap cycles the mechanism and the fifth fires again. **R** fires the rifle. With other weapons, **L + D-pad Right** throws a hand grenade.
- **Suppressors** can now be fitted or removed from the pause menu. Let go of L, press **START** and tap **L** on **Continue**. **L + SELECT** still works.
- The first bullet of a fresh burst goes where you're aiming. Subsequent shots follow the weapon's spread and recoil. Your hands and weapon now follow the target together. Aim assist only works when firing from the hip on Easy and Normal.
- Holding **L** now zooms in less, including on the RPG. On the Walther 2000, **L + SELECT** switches between 2× and 5×.

#### Graphics, sound and languages

- Adjust **contrast** from −2 to +2 under **Options → Picture Setup** or while paused. The default is 0. Weapon and HUD colours stay unchanged.
- Tracers show outgoing and incoming fire. In stereo, you can hear which side a bullet passes on. Muzzle flashes light up walls, characters and smoke. Impacts kick up sparks, dust and debris.
- Updated lighting and clouds across all eight missions, with new shadows and reflections on 31 weapon models. The background gradually blurs during reloads while your hands and sights stay sharp.
- Reduced flicker on walls and ceilings as you turn, on metal siding at the Foundry and on distant bridge structures. Fixed overlapping intact and damaged models on several barrels and vehicles.
- **French** joins English, Russian, Czech, Polish, Ukrainian, Spanish and German for menus, tips and cutscene subtitles. The original voice tracks are unchanged.

#### Campaign

- Veblensk now has grenade pickups. Restored the checkpoint gate and its prompt in Treneska. Shoot it, hit it with **L + D-pad Down** or blow it up. Grenades stay in flight between areas.
- Restored 336 missing objects in Treneska and another 315 across six missions, including fences, cars, hospital beds and crates. It's easier to see what's blocking your path. Level boundaries and objective requirements are unchanged.
- Patrols at Tivliz Asylum and Graznei Bridge no longer turn back towards waypoints they've passed. Spotting you or hearing an alarm interrupts their patrol.
- Reduced pauses when switching weapons. Fixed a loading failure on the way to Vratska Dockyard. If the game can't read a weapon model, it now names the affected file.

#### Upgrading from 1.1

1. Back up the entire `PSP/GAME/BLACKPSP` folder from your memory card to your PC. Rebuild the game in PAKStudio 0.4.0 using your own BLACK USA PS2 disc image.
2. Choose **PSP-2000/3000** for 64 MiB or **PSP-1000 Beta** for 32 MiB. Copy the new `EBOOT.PBP` and all seven PAK files into the existing folder. PSP-1000 also needs `RAM32.PAK`. Keep the two builds separate.
3. Leave your saves and settings in place. In PPSSPP, both earlier 1.2 builds loaded a 1.1 profile with all eight missions completed and kept its stats, language and control settings.

**Known issues.** Memory Stick reads can cause pauses on PSP-1000. Distant edges may still shimmer and heavy firefights can slow down. Both PPSSPP profiles passed the Treneska grenade test with the fix from 1.1. This scenario still needs testing on physical PSPs.


---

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
