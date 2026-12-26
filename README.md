[![BLACK PSP 1.2 · Watch the update in 55 seconds](media/cover-en.jpg)](https://github.com/sldrug/BLACK-PSP/releases/download/v1.2/BLACK-PSP-1.2-Update.mp4)

**[Download PAKStudio 0.4.0 for Windows](https://github.com/sldrug/BLACK-PSP/releases/download/v1.2/PAKStudio-0.4.0-BLACK-1.2-win64.zip)** · [Watch the trailer · MP4](https://github.com/sldrug/BLACK-PSP/releases/download/v1.2/BLACK-PSP-1.2-Update.mp4) · [Русский](README.ru.md)

# BLACK PSP 1.2

Play the eight-mission campaign on PSP or in PPSSPP. This unofficial PortPAK project uses PAKEngine. The download is a Windows converter that builds your personal copy from your own **BLACK (USA) PS2 disc image, SLUS-21376, revision 1.00**. The ZIP excludes the disc image and the ready-to-play game.

**Still playing 1.1?** [Back up your saves and rebuild](Update.md#en). Version 1.2 adds a **PSP-1000 beta**, French menus and subtitles, adjustable contrast and new lighting. The belt and bolt now stop cycling after the last shot on both the standard and silver M249. [See all changes](CHANGELOG.md)

## Quick start

1. **Extract the whole ZIP** on Windows 10/11 x64. Allow 12 GiB free on the PC and 3 GiB on a homebrew-enabled PSP. Run `PAKStudio.exe` and choose **EN**.
2. **Choose the target** in PAKStudio. Use **PSP-2000 / 3000** for a Slim or standard PPSSPP setup. Choose **PSP-1000 Beta** for the original 32 MiB handheld. Select the ISO and an empty output folder on the PC, then choose **PSP FOLDER → COMPILE**.
3. **Copy the game** into `PSP/GAME/BLACKPSP/` on the memory card. Both builds need `EBOOT.PBP` and seven PAK files. The beta also needs `RAM32.PAK`. Keep each build together. Eject safely and launch **Game → Memory Stick → BLACK**. In PPSSPP, open the generated `EBOOT.PBP`.

[Illustrated setup guide](Guide.md#setup) · [SHA-256](https://github.com/sldrug/BLACK-PSP/releases/download/v1.2/PAKStudio-0.4.0-BLACK-1.2-win64.zip.sha256) · [Test coverage and known issues](KNOWN-ISSUES.md#en)

## Gameplay

| M249 on Graznei Bridge | P90 at Vratska Dockyard |
| --- | --- |
| [![M249 burst](media/bridge.gif)](media/bridge.gif) | [![P90 burst](media/port.gif)](media/port.gif) |
| [![Walther 2000, 5×](media/03-scope.png)](media/03-scope.png) | [![RPG shot](media/04-rpg.png)](media/04-rpg.png) |
| [![AK-47 in Veblensk](media/06-ak.png)](media/06-ak.png) | [![Control setup in French](media/layout.png)](media/layout.png) |

[Open the gallery](Gallery.md) · PPSSPP at 480 × 272. The footage uses detailed enemy models at all distances. When you aim manually, the game can draw one enemy near the crosshair in more detail, including at 2× and 5× zoom. Performance varies on hardware.

Hold **L** to aim and press **R** to fire. With the M16A2 equipped, hold **L** and tap **D-pad Right** to fire the M203. With other weapons the same combination throws a hand grenade. [Controls, zoom and suppressors](CONTROLS.md)

## Bugs and feedback

[![Report a bug](media/bug.svg)](https://github.com/sldrug/BLACK-PSP/issues/new?template=bug.yml) [![Share feedback](media/feedback.svg)](https://github.com/sldrug/BLACK-PSP/issues/new?template=feedback.yml)

Check [open issues](https://github.com/sldrug/BLACK-PSP/issues) first. Include the PSP model, mission, nearest landmark and what you pressed. Reports are public. Keep personal paths, disc images, game files and saves private.

[PortPAK on Telegram](https://t.me/PortPAK_Dev) · Independent fan project. All original game materials and trademarks belong to their respective owners. AI tools assisted with development, testing and video editing.
