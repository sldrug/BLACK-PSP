# BLACK PSP 1.1 · Известные проблемы / Known issues

[English](README.md) · [Русский](README.ru.md) · [Gameplay / Геймплей](Gallery.md)


## Русский

При ошибке `Resource mismatch hud` откройте [0.3.0](https://github.com/sldrug/BLACK-PSP/releases/tag/v1.1), выберите прежний ISO и пустую выходную папку. Если сборка снова остановится, пришлите только последнюю строку ошибки без личных данных.

В личной сборке 1.1 проверена игра на PSP-3008. В PPSSPP все восемь глав пройдены на четырёх сложностях с записанным вводом. На дальних границах объектов возможно мерцание. [Сообщить об ошибке](https://github.com/sldrug/BLACK-PSP/issues/new?template=bug-ru.yml)

Новые анимации и звук проверялись в PPSSPP и на ПК. Громкость и баланс могут отличаться от PS2. **PSP-1000 не поддерживается.** Игре нужно больше памяти, чем есть у этой модели.

- **Стыки пола.** После исправления в PPSSPP проверены 72 пары кадров из восьми миссий. На самой PSP нужна повторная проверка в движении. Особенно полезны примеры из последних миссий. Укажите ближайший ориентир и направление взгляда.
- **Поражение.** Падение, титр **MISSION FAILED** и меню сверяли с записями BLACK USA в PCSX2. Время перехода проверяли при гибели игрока в ГУЛАГе. Для других причин провала миссии возможны отличия.
- **Управление.** При сообщении о проблеме укажите схему **CLASSIC** или **SWAPPED** и держали ли вы **L**. Если видите **LAYOUT SAVE FAILED**, выбор схемы может не сохраниться после перезапуска.
- **Кампания.** В насыщенных сценах возможны краткие просадки частоты кадров. При смене секторов может быть заметна подгрузка. Движение двери в ГУЛАГе и патруля в Тренеске может отличаться от оригинала PS2.

Конвертер поддерживает **BLACK USA для PS2, SLUS-21376, версия 1.00**. Другой регион, перевод или модификация могут изменить файлы. При несовпадении обязательных данных сборка остановится.

Перед обновлением скопируйте свою папку **BLACKPSP** на ПК. При обрыве USB прекратите перенос. Проверьте соединение и целостность файлов до запуска. В [памятке](CONTROLS.md) есть управление и советы по отправке отзывов.

## English

If PAKStudio reports `Resource mismatch hud`, use [0.3.0](https://github.com/sldrug/BLACK-PSP/releases/tag/v1.1) with the same ISO and an empty output folder. If it fails again, share only the last error line with personal details removed.

The developer played a personal 1.1 build on a PSP-3008. In PPSSPP, recorded inputs completed all eight chapters on all four difficulties. Some distant edges may shimmer. [Report a bug](https://github.com/sldrug/BLACK-PSP/issues/new?template=bug.yml)

Animation and sound checks use PPSSPP and a PC. Levels and mix may differ from PS2. **PSP-1000 is unsupported.** The game needs more memory than this model has.

- **Floor seams.** We checked the fix in 72 frame pairs across all eight missions in PPSSPP. We still need feedback on movement and turns on a real PSP. Examples from the later missions are especially helpful. Include the nearest landmark and the direction you were facing.
- **Mission failure.** The fall, **MISSION FAILED** title and menu were compared with footage of BLACK USA running in PCSX2. Timing was measured for player deaths in the Gulag. Other mission failure conditions may differ.
- **Controls.** If you report a problem, mention **CLASSIC** or **SWAPPED** and whether you were holding **L**. If **LAYOUT SAVE FAILED** appears, the game may forget your choice after a restart.
- **Campaign.** Busy scenes may slow down. Short loading pauses can occur at sector boundaries. The Gulag door and the patrol in Treneska may behave differently from the PS2 original.

The converter supports **BLACK USA for PS2, SLUS-21376, version 1.00**. Other regions, translations and modifications can change the files. Conversion stops if required data doesn't match.

Back up your **BLACKPSP** folder to your PC before updating. If USB disconnects mid-transfer, stop the transfer. Check the connection and verify your files before launching. See [controls and feedback](CONTROLS.md) for reporting tips.
