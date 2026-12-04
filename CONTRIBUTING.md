# Contributing to Youplay

Youplay welcomes developers who want to learn from the project and improve it. Until the public source kit is imported and reviewed, contributions here are limited to documentation and reproducible reports. See [build status](docs/BUILDING.md).

## Report a bug

For a non-security bug, [open an issue](https://github.com/krishn4w/Youplay/issues) with:

- Android version and phone model.
- Youplay version, and whether it is the public or private edition.
- Import type: ZIP, single-part RAR4/RAR5 or folder, where relevant.
- Steps to reproduce, expected behavior and what actually happened.
- A minimal example you have permission to share, if one is needed.

Do not upload commercial games, private saves, signing material or credentials. Remove sensitive information from logs and screenshots before sharing them. For vulnerabilities, follow [SECURITY.md](SECURITY.md) instead of posting details in a public issue.

## Propose a change

1. Start from the current `main` branch and make a focused branch.
2. Keep the change small enough to review and explain the problem it solves.
3. Preserve the MIT license and all third-party copyright, license and source notices.
4. Check documentation links. For code changes after source publication, follow the actual build and test instructions and record the commands, environment and results.
5. Open a pull request with a concise description, validation performed and any remaining limitations. Clearly state checks you could not run.

Keep keystores, private keys, passwords, credentials, APKs, build outputs and caches out of commits. Development fixtures must be redistributable and must not be bundled into the public APK.

Do not invent build commands, screenshots, compatibility claims, badges or download links. Add GitHub Actions workflows only when the maintainer requests them.

## Release changes

A pull request is not release approval. Follow the [release checklist](RELEASE-NOTES-DRAFT.md); publishing or tagging requires the maintainer’s explicit approval and confirmation that the exact signed public APK was tested on a phone. Never upload an unsigned APK as the public download.
