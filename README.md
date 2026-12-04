<div align="center">

# Y O U P L A Y

**Your stories. Your device. Your controls.**

An offline, native Android launcher for compatible Ren’Py visual novels.

![Android](https://img.shields.io/badge/Android-10%2B-171717?style=for-the-badge&logo=android)
![ARM64](https://img.shields.io/badge/Architecture-ARM64-171717?style=for-the-badge)
![MIT](https://img.shields.io/badge/License-MIT-171717?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0.0%20Pending-171717?style=for-the-badge)

[Features](#features) · [Compatibility](#compatibility) · [Releases](https://github.com/krishn4w/Youplay/releases) · [Report an issue](https://github.com/krishn4w/Youplay/issues)

</div>

---

## About

Youplay brings compatible local visual novels to Android with a monochrome interface, customizable controls and an offline game library. Bring your own legally obtained games. No games are bundled or downloaded by Youplay.

## Features

| Feature | Description |
| :--- | :--- |
| Archive import | ZIP, single-part RAR4/RAR5 and local folders via Android's file picker |
| Native runtime | Ren’Py 8.6.2 integration |
| Touch and gamepad | Optional floating D-pad and ABXY controls |
| Custom controls | Per-game mapping, size and opacity |
| Game library | Search, favourites, rename and sorting |
| Library organization | Remove and restore entries without deleting saves |
| Save management | Per-game ZIP backup, export and restore |
| Offline experience | No account, ads or internet access requested by the app |

## Compatibility

| Requirement | Support |
| :--- | :--- |
| Android | 10 or newer |
| CPU | ARM64 |
| Graphics | OpenGL ES 3.0 |
| Engine | Compatible Ren’Py 8 games |
| Unsupported | Separate Ren’Py 7 runtime, Live2D, Windows-dependent games, other engines, USB play-in-place, 7z, encrypted or split archives |

Compatibility varies by game. Youplay is not a Windows emulator.

## Getting started

Once a signed public APK is available:

1. Download it from [GitHub Releases](https://github.com/krishn4w/Youplay/releases).
2. Install the APK on a compatible Android device.
3. Import a trusted ZIP, RAR or game folder.
4. Select a game and start playing.
5. Customize controls and back up saves as needed.

Only open games and save backups you trust. Ren’Py scripts can execute code under the app's identity.

## Release status

Version 1.0.0 is prepared for public release, but signing, exact-build device testing and dependency compliance checks remain pending. The unsigned APK is not an installable public release.

Private testers should retain their existing installation. The public edition uses a separate application ID; export backups, re-import games and verify restored progress before removing the old app.

## Development

The project uses Java for the Android application, C for native archive integration, and Python-based Ren’Py runtime components. Source files, build instructions and dependency notices are pending upload.

## Contributing

Youplay is intended to help developers learn, experiment and collaborate. Contributions, reproducible bug reports and documentation improvements are welcome as the source becomes available.

When reporting an issue, include Android version, device architecture, app version and steps to reproduce. Do not upload copyrighted game files or private save data.

## License

Original Youplay code is licensed under the [MIT License](LICENSE). Third-party components remain subject to their respective licenses and notices. Youplay is an independent project and is not affiliated with Ren’Py or JoiPlay.

---

<div align="center">

**Built for players. Open for developers.**

[GitHub](https://github.com/krishn4w/Youplay) · [Issues](https://github.com/krishn4w/Youplay/issues)

</div>
