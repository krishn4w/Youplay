# Build status

**Blocked: the public source kit is not available in this checkout.** This repository cannot currently build an APK. This page records what is needed for a verified build guide; it is not a build recipe.

The maintainer’s `Youplay-GitHub-Repository-Prompt(1).md` names `Youplay-1.0.0-Public-Release-Kit.zip` as the source of truth. That archive was not accessible during this documentation update. No build or test suite was run.

## Expected source layout

The handoff specifies the following paths. They are not yet present:

| Path | Purpose stated in the handoff |
| --- | --- |
| `AndroidManifest.xml` | Android application manifest |
| `src/com/yuki/novels/` | Library, import, saves, settings and controls |
| `res/` | Android resources, including `drawable-nodpi/youplay_icon.png` |
| `runtime/` | Ren’Py Android integration and packaging |
| `native/` | Native RAR bridge and its build recipe |
| `scripts/` | Owner-side release signing helper |
| `tests/` and `fixture/` | Development tests and fixtures |
| `licenses/` and `THIRD_PARTY_NOTICES.md` | Dependency notices and pinned artifact inventory |

The handoff identifies Ren’Py 8.6.2, Android 10+ and ARM64. These are reported runtime/compatibility details, not a complete build toolchain specification.

## Before publishing build instructions

1. Obtain the actual release kit, inspect its contents before running anything, and compare it with the current repository. Preserve existing work and import approved source at the repository root through a focused pull request.
2. Review source, scripts and configuration for credentials, private signing material, machine-specific secrets, APKs and generated build outputs. Keep those out of Git. Keep development game fixtures out of the public APK.
3. Preserve all bundled-component notices, copyright statements, pinned versions, source references and build recipes. Determine any required corresponding-source or other distribution materials from the actual components. The project MIT license does not replace their terms.
4. Read the kit’s real build documentation and record its supported host environment, exact SDK/NDK/JDK and other tool versions where required, dependency acquisition steps, build commands and output locations. Do not assume a Gradle project or add speculative tasks.
5. Run the documented development build and tests, recording commands and results. Distinguish a development build from the owner-signed public release.

The README hero embeds the original logo recovered from the checksum-verified signed APK. The UI images are unmodified screenshots supplied by the maintainer; see [asset provenance](SCREENSHOTS.md). These documentation assets do not replace the missing source kit.

Publication and device-test requirements are tracked in [the release draft](../RELEASE-NOTES-DRAFT.md). No GitHub Actions workflow is part of this update.
