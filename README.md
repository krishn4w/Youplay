<div align="center">

<img src="docs/assets/youplay-hero.svg" alt="Youplay — your stories, your device, your controls" width="1200">

An offline Android launcher for compatible local Ren’Py visual novels.

[Downloads](https://github.com/krishn4w/Youplay/releases/tag/1.0.0) · [Build status](docs/BUILDING.md)

</div>

## Status

The public repository currently contains documentation; the source kit, build recipes and dependency notices are pending import and review. Features and requirements below follow the maintainer’s 1.0.0 handoff, not a source or build audit.

Youplay 1.0.0 is available from the release linked above. The uploaded APK’s size and SHA-256 match the locally verified, v3-signed candidate. The maintainer confirmed installation, imports, gameplay and save/reload on a phone using that exact public APK. Source and dependency review remain pending; see the [release notes draft and asset checklist](RELEASE-NOTES-DRAFT.md).

## What it does

- Imports ZIP, single-part RAR4/RAR5 and folders through Android’s file picker; detects archive formats from their contents.
- Supports touch-first play with optional, hideable floating D-pad and ABXY controls, plus per-game remapping, size and opacity.
- Organizes a local library with search, sorting, favourites, rename and reversible removal.
- Backs up and restores saves. No games are bundled.

## Screenshots

<p align="center">
  <img src="docs/assets/screenshots/library.webp" alt="Youplay library with archive and folder import, search and sorting" width="220">
  <img src="docs/assets/screenshots/sort-library.webp" alt="Sort library by recent activity, newest imports or title" width="220">
  <img src="docs/assets/screenshots/help.webp" alt="Youplay 1.0.0 Help showing controls and compatibility guidance" width="220">
</p>

Actual screenshots supplied by the maintainer. [View the gallery and asset provenance](docs/SCREENSHOTS.md).

## First launch

1. Download the signed APK from [the 1.0.0 release](https://github.com/krishn4w/Youplay/releases/tag/1.0.0) and install it on a compatible Android device.
2. Select a trusted game archive or folder with Android’s file picker.
3. Open the imported game from the library.
4. Tap **Controls** if you want the floating overlay.

Only import games and save backups you trust; game scripts can execute code. Private testers should keep the private edition until games have been reimported and restored saves checked in the public edition, which uses separate app storage.

## Compatibility

Android **10+**, **ARM64**, with **Ren’Py 8.6.2** integration specified by the handoff. Compatibility varies by game; controller save/load shortcuts depend on the game.

There is no general Windows EXE support, separate Ren’Py 7 runtime, Live2D, USB play-in-place, 7z, encrypted archives or split archives.

## Development

Read the [build status and prerequisites for documenting a real build](docs/BUILDING.md), [contribution guide](CONTRIBUTING.md) and [security policy](SECURITY.md). Build commands and test results will be documented after the actual source kit is reviewed.

## License and credits

Original Youplay code is covered by the existing [MIT License](LICENSE). Third-party components retain their own licenses, notices and applicable source requirements; the dependency inventory is pending the source kit review.

Youplay is a standalone launcher, not an official Ren’Py or JoiPlay plugin.
