# BLACK PSP 1.2.1 · Known issues / Ограничения

[English](#en) · [Русский](#ru) · [Update / Обновление](Update.md)

## EN

**1.2.1** adds Italian text. The existing Italian audio option covers the first briefing. On PSP-1000, the game reads assets from `RAM32.PAK` as needed. It never writes memory pages back to that file.

- **PSP-1000 Beta.** Use the 32 MiB build including `RAM32.PAK`. Memory Stick reads can cause pauses. Keep a backup of your saves.
- **Performance and visuals.** Heavy firefights can slow down. Some distant edges may still shimmer, particularly when turning. The trailer uses PPSSPP with detailed enemies throughout. When you aim manually, the game can draw one enemy near the crosshair in more detail, including at 2× and 5× zoom.
- **Treneska.** Version 1.0 could crash when a grenade exploded near the caves. The fix introduced in 1.1 is included in 1.2. We repeated the throw in PPSSPP on both memory profiles, including after loading a checkpoint. If it still happens on a PSP, tell us the model, game version, location, weapon and whether you resumed from a checkpoint.

**What was tested.** Both 1.2 builds completed a recorded Normal run through all eight missions and 42 sectors in PPSSPP using the 32 and 64 MiB profiles. Both loaded a test save from 1.1. Frame rates and manual playthroughs on real PSPs remain unverified for this build.

[Report a bug](https://github.com/sldrug/BLACK-PSP/issues/new?template=bug.yml) · Reports are public. Include the version and model. Keep personal information, ISO files, game data and saves private.

## RU

**1.2.1** добавляет итальянский текст. Существующая настройка итальянской озвучки относится к первому брифингу. На PSP-1000 игра по мере необходимости читает ресурсы из `RAM32.PAK`. Данные из оперативной памяти в этот файл не записывает.

- **PSP-1000 Beta.** Нужна сборка на 32 МиБ с файлом `RAM32.PAK`. Во время чтения карты возможны паузы. Сохраните резервную копию прогресса.
- **Производительность и графика.** В тяжёлых боях возможны просадки. Края отдалённых объектов иногда мерцают при поворотах. В ролике из PPSSPP у бойцов на всех дистанциях повышенная детализация. При ручном прицеливании игра может показать одного противника у перекрестия детальнее, в том числе в оптике 2× и 5×.
- **Тренеска.** В 1.0 взрыв гранаты у пещер мог привести к сбою. В 1.2 сохранили исправление из 1.1. В PPSSPP проверили броски на обоих профилях памяти, в том числе после загрузки контрольной точки. Если сбой повторится на приставке, укажите модель, версию игры, место, оружие и загружали ли вы сохранение.

**Что проверили.** Обе сборки 1.2 прошли в PPSSPP все восемь миссий и 42 сектора на Normal по записи управления с профилями 32 и 64 МиБ. Обе загрузили тестовое сохранение из 1.1. Замеры FPS и ручное прохождение этой сборки на реальных PSP ещё впереди.

[Сообщить об ошибке](https://github.com/sldrug/BLACK-PSP/issues/new?template=bug-ru.yml) · Обращения видны всем. Укажите версию и модель. Скройте личные данные, не прикладывайте ISO, файлы игры и сохранения.
