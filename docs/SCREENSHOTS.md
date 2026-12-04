# UI screenshots and asset provenance

These are actual, unmodified screenshots supplied by the maintainer on 4 December 2026. They show the library, favourites, sort dialog and Help dialog. The Help screen identifies Youplay 1.0.0; the screenshots alone do not establish the installed APK’s checksum. The maintainer separately confirmed phone testing of the exact public APK, as recorded in [the release notes draft](../RELEASE-NOTES-DRAFT.md).

| Library | Favourites |
| --- | --- |
| <img src="assets/screenshots/library.webp" alt="Empty game library with import actions" width="300"> | <img src="assets/screenshots/favourites.webp" alt="Favourites filter with an empty favourites list" width="300"> |

| Sort library | Help |
| --- | --- |
| <img src="assets/screenshots/sort-library.webp" alt="Recent activity, newest imports and title sort options" width="300"> | <img src="assets/screenshots/help.webp" alt="Youplay 1.0.0 Help and compatibility guidance" width="300"> |

No game files or saves are included with these images. These captures are UI examples, not gameplay or compatibility test evidence.

## Original logo and hero

`assets/youplay-icon.png` was extracted unchanged from `res/drawable-nodpi-v4/youplay_icon.png` in the signed APK identified in [the release draft](../RELEASE-NOTES-DRAFT.md). It is the app’s actual four-button mark. Its SHA-256 is:

```text
25eca3ac176a75820bbcf7f47541e541e93b81b3f32319da6f75d05b95fd442d
```

`assets/youplay-hero.svg` now contains the maintainer-approved, AI-generated gothic anime banner as an embedded PNG. It uses a stylized four-button mark inspired by the app's branding; the original app icon remains unchanged in `assets/youplay-icon.png`. The banner is promotional artwork, not an app screenshot. The SVG contains no scripts or external assets.

The source kit has been supplied; source publication and full build/dependency verification remain pending. Extracting this documentation asset does not establish source correspondence for the APK or complete the dependency review.
