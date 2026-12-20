# BLACK PSP 1.1 · Updating from 1.0 / Обновление с 1.0

[English](#en) · [Русский](#ru)

## EN

**Keep your saves.** Copy the entire `PSP/GAME/BLACKPSP` folder from your memory stick to a safe place on your PC. Use a separate working folder for the build.

### 1. Update PAKStudio on Windows

Open PAKStudio and click **Update and restart**. If the prompt doesn’t appear, open **Updates**. You can also [download PAKStudio 0.3.0](https://github.com/sldrug/BLACK-PSP/releases/tag/v1.1) and extract it to a new folder. The prompt shown below is from 0.2.7.

![PAKStudio 0.2.7 update prompt](media/upgrade-110-en.png)

### 2. Build BLACK 1.1

Updating the converter alone leaves the game on the PSP unchanged. Use your original BLACK USA PS2 image (SLUS-21376, revision 1.00). Select the previous output folder on your PC or a new empty folder. Choose **PSP folder → Compile**. Allow 12 GiB free on the PC and wait for the build to finish.

![Choose PSP folder and Compile](media/builder-110-en.png)

### 3. Copy the eight game files

Open `PSP/GAME/BLACKPSP` in the output. Copy **EBOOT.PBP and all seven PAK files** into `PSP/GAME/BLACKPSP` on your memory stick, replacing the matching files. Keep the existing folder and all saves and settings. Safely eject the drive and launch BLACK.

**PPSSPP** · Update those same eight files in your existing game folder and open EBOOT.PBP.

**Unknown installation?** Build to an empty PC folder and keep the original backup. If the USB connection drops, check the memory stick and restore your backup before playing.

## RU

**Сначала сохраните прогресс.** Скопируйте с карты всю папку `PSP/GAME/BLACKPSP` в надёжное место на ПК. Для сборки используйте другую папку.

### 1. Обновите PAKStudio в Windows

Запустите PAKStudio и нажмите **Обновить и перезапустить**. Если предложение не появилось, откройте **Обновления**. Можно также [скачать PAKStudio 0.3.0](https://github.com/sldrug/BLACK-PSP/releases/tag/v1.1) и распаковать в новую папку. Ниже показано окно версии 0.2.7.

![Предложение обновить PAKStudio](media/upgrade-110-ru.png)

### 2. Соберите BLACK 1.1

Обновление программы само по себе не меняет игру на PSP. Выберите свой прежний образ BLACK USA для PS2, SLUS-21376, ревизия 1.00. Укажите прежнюю папку сборки на ПК или новую пустую папку. Выберите **Папка PSP → Скомпилировать**. Оставьте 12 ГиБ свободного места на ПК и дождитесь завершения сборки.

![Выбор режима сборки](media/builder-110-ru.png)

### 3. Перенесите восемь файлов игры

Откройте `PSP/GAME/BLACKPSP` в папке сборки. Скопируйте **EBOOT.PBP и все семь файлов PAK** в `PSP/GAME/BLACKPSP` на карте с заменой совпадающих файлов. Сохраните саму папку, настройки и файлы прогресса. Безопасно извлеките карту и запустите BLACK.

**PPSSPP** · Обновите те же восемь файлов в папке игры и откройте EBOOT.PBP.

**Программа не узнала старую версию?** Выберите пустую папку на ПК и сохраните резервную копию. При обрыве USB проверьте карту и восстановите копию до запуска игры.
