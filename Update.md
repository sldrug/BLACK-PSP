# BLACK PSP 1.1 → 1.2

[English](#en) · [Русский](#ru) · [Setup / Установка](Guide.md)

## EN

**Back up first.** Close BLACK and copy the entire `PSP/GAME/BLACKPSP` folder from the card to a safe place on the PC. Keep this copy separate from the build. In PPSSPP, save in game and back up your existing game folder. Load your in-game profile after updating instead of resuming an old emulator state.

1. [Download PAKStudio 0.4.0 for Windows](https://github.com/sldrug/BLACK-PSP/releases/download/v1.2/PAKStudio-0.4.0-BLACK-1.2-win64.zip) and extract to a fresh folder. Updating the converter alone leaves the game on the PSP unchanged.
2. Select your own **BLACK USA PS2 image, SLUS-21376, v1.00** again. Choose **PSP-2000 / 3000** or **PSP-1000 Beta**, a new empty output folder on the PC and **PSP FOLDER → COMPILE**. Wait for the build to finish.
3. In the existing `PSP/GAME/BLACKPSP` folder, replace **only the game files** listed below with files from the same new build. Leave saves, settings and other files in place. Eject safely, open **BLACK** and check your profile and unlocked missions.

| Target | Files to copy |
| --- | --- |
| PSP-2000 / 3000 | `EBOOT.PBP`, `FPGUNS.PAK`, `FRONT.PAK`, `MOTION.PAK`, `SECTOR.PAK`, `SOUND.PAK`, `STORY.PAK`, `WORLD.PAK` |
| PSP-1000 Beta | The same eight **names** from the 1000 build, plus `RAM32.PAK` |

Keep builds separate. The executable differs between models. If something goes wrong, set the new folder aside and restore the whole backup. Keep any progress made after updating separate.

## RU

**Сначала сделайте резервную копию.** Закройте BLACK. Скопируйте всю папку `PSP/GAME/BLACKPSP` с карты в надёжное место на ПК. Для сборки используйте другую папку. В PPSSPP сохранитесь через меню игры и сделайте копию текущей папки игры. После обновления загрузите профиль в игре, а не старое состояние эмулятора.

1. [Скачайте PAKStudio 0.4.0 для Windows](https://github.com/sldrug/BLACK-PSP/releases/download/v1.2/PAKStudio-0.4.0-BLACK-1.2-win64.zip) и распакуйте в новую папку. Само обновление конвертера оставляет игру на PSP без изменений.
2. Снова укажите свой **образ BLACK USA для PS2, SLUS-21376, версия 1.00**. Выберите **PSP-2000 / 3000** или **PSP-1000 Beta**, новую пустую папку назначения на ПК и **ПАПКА PSP → СКОМПИЛИРОВАТЬ**. Дождитесь окончания сборки.
3. В существующей папке `PSP/GAME/BLACKPSP` замените **только файлы из таблицы**. Сохранения, настройки и остальные файлы оставьте на месте. Безопасно извлеките карту, откройте **BLACK**, проверьте профиль и открытые миссии.

| Модель | Файлы для копирования |
| --- | --- |
| PSP-2000 / 3000 | `EBOOT.PBP`, `FPGUNS.PAK`, `FRONT.PAK`, `MOTION.PAK`, `SECTOR.PAK`, `SOUND.PAK`, `STORY.PAK`, `WORLD.PAK` |
| PSP-1000 Beta | Восемь файлов с теми же **именами** из сборки для 1000 и дополнительный `RAM32.PAK` |

Не смешивайте сборки. У моделей разные исполняемые файлы. Если что-то пошло не так, сохраните новую папку отдельно и верните резервную копию целиком. Так останется копия прогресса, полученного после обновления.
