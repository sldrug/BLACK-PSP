# BLACK for PSP

[English](README.md) · [Русский](README.ru.md) · [Gameplay / Геймплей](Gallery.md)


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
