# BLACK PSP 1.2.1 · Setup / Установка

[English](#setup) · [Русский](#ru) · [Controls / Управление](CONTROLS.md) · [Update / Обновление](Update.md)

## Setup

### 1. Prepare your PC

[Download PAKStudio 0.4.1](https://github.com/sldrug/BLACK-PSP/releases/download/v1.2.1/PAKStudio-0.4.1-BLACK-1.2.1-win64.zip) and extract it to a new folder. Use Windows 10/11 x64. Allow **12 GiB free** for a folder build from an ISO, including 8 GiB for temporary files. Leave more space when unpacking a 7z archive or creating a ZIP. If your system drive is full, select **Working folder → Change** and choose a different drive.

Use your own BLACK (USA) PS2 image, **SLUS-21376, revision 1.00**. For 7z input install 7-Zip and use a single ISO without password protection. If you already play 1.1 or 1.2, [make a backup first](Update.md#en).

### 2. Choose your PSP and compile

Run `PAKStudio.exe` and select **EN**. The first selector is the PSP model. The second controls the output format. Select your image and a new output folder on the PC. Choose **PSP FOLDER → COMPILE**. The screenshots show where to find the model buttons.

| PSP-2000 / 3000 · 64 MiB | PSP-1000 Beta · 32 MiB |
| --- | --- |
| [![Standard profile](media/builder-en-3000.png)](media/builder-en-3000.png) | [![Beta profile](media/builder-en-1000.png)](media/builder-en-1000.png) |
| EBOOT.PBP + 7 PAK files | EBOOT.PBP + 7 PAK files + RAM32.PAK |

### 3. Play

If you chose ZIP, extract the output first. Open `PSP/GAME/BLACKPSP` inside the output folder. Copy that entire game folder to the same location on a homebrew-enabled PSP. Allow **3 GiB** on the memory card. Eject safely. Go to **Game → Memory Stick → BLACK**. Press **×** to confirm your language, then your controls.

In PPSSPP, use the standard profile by default. To test the beta, select PSP-1000 in the emulator and use the matching build. Open the generated `EBOOT.PBP`. The original PS2 image is only used on the PC during conversion.

**Italiano** is the last entry on the language screen. Returning players can select **Options → Language → Italiano**. Under **Opzioni**, set **Sottotitoli dei filmati** to **Sì**. The first briefing has a separate audio setting.

## RU

### 1. Подготовьте ПК

[Скачайте PAKStudio 0.4.1](https://github.com/sldrug/BLACK-PSP/releases/download/v1.2.1/PAKStudio-0.4.1-BLACK-1.2.1-win64.zip) и распакуйте в новую папку. Нужна Windows 10/11 x64. При сборке из ISO в папку оставьте **12 ГиБ** свободного места, из них 8 ГиБ для временных файлов. Для распаковки 7z и создания ZIP потребуется дополнительное место. Если на системном диске тесно, выберите **Рабочая папка → Изменить** и укажите другой диск.

Поддерживается собственный образ BLACK (USA) для PS2, **SLUS-21376, версия 1.00**. Для архива 7z установите 7-Zip. В архиве должен быть один ISO без пароля. Если уже играете в 1.1 или 1.2, [сначала сделайте резервную копию](Update.md#ru).

### 2. Выберите модель и соберите игру

Откройте `PAKStudio.exe` и нажмите **RU**. Вверху выберите модель приставки, укажите образ и новую папку назначения на ПК. В нижней части окна выберите **ПАПКА PSP → СКОМПИЛИРОВАТЬ**. Нажмите на картинку, чтобы посмотреть расположение кнопок.

| PSP-2000 / 3000 · 64 МиБ | PSP-1000 Beta · 32 МиБ |
| --- | --- |
| [![Обычная версия](media/builder-ru-3000.png)](media/builder-ru-3000.png) | [![Бета-версия](media/builder-ru-1000.png)](media/builder-ru-1000.png) |
| EBOOT.PBP и 7 файлов PAK | EBOOT.PBP, 7 файлов PAK и RAM32.PAK |

### 3. Запустите BLACK

Если выбрали ZIP, распакуйте результат. В папке назначения откройте `PSP/GAME/BLACKPSP`. Скопируйте папку игры по тому же пути на карту PSP с поддержкой homebrew. Подготовьте **3 ГиБ** свободного места на карте. После безопасного извлечения выберите **Игра → Memory Stick → BLACK**. При первом запуске кнопкой **×** подтвердите язык, затем управление.

В PPSSPP обычно подходит сборка для PSP-2000 / 3000. Для проверки беты выберите в эмуляторе PSP-1000 и откройте `EBOOT.PBP` из соответствующей сборки. Образ PS2 нужен только конвертеру на ПК.

**Italiano** — последний пункт списка при первом запуске. Если профиль уже создан, выберите **Настройки → Язык → Italiano**. Затем в **Opzioni** включите **Sottotitoli dei filmati → Sì**. Звук первого брифинга настраивается отдельно.
