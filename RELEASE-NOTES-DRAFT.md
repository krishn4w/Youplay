# Youplay 1.0.0 — release draft

**Not published. Do not tag or publish until the exact signed public APK passes phone testing and the maintainer explicitly approves release.** The source kit and third-party distribution review are also pending.

## Proposed release description

Youplay 1.0.0 is an offline Android launcher for compatible local Ren’Py visual novels. Import a ZIP, single-part RAR4/RAR5 or game folder, play with touch or optional remappable floating controls, and back up saves. Requires Android 10+ on a 64-bit ARM device. Bring your own trusted games and save backups; no games are bundled.

The handoff specifies Ren’Py 8.6.2 integration. Compatibility varies by game. This release does not provide a separate Ren’Py 7 runtime, Live2D, general Windows EXE support, USB play-in-place, 7z, encrypted archives or split archives. Controller save/load shortcuts depend on the game.

Private testers: this edition installs alongside the private one with separate app storage. Keep the old app until games have been reimported and restored save backups checked in the public edition.

## Candidate identity

Version, version code and app ID are recorded from the maintainer’s handoff and have not been checked against source:

| Field | Value |
| --- | --- |
| Version | `1.0.0` |
| Android version code | `7` |
| Public application ID | `com.krishn4w.youplay` |
| Signed candidate filename | `Youplay-1.0.0-arm64.apk` |
| Candidate size | `26,913,615` bytes |

APK file SHA-256:

```text
604422dfa677ed824120cf28247bf9b2b53c68aa66d59f746b4c34f53f559faf
```

Public signing certificate SHA-256 (not the APK file checksum):

```text
a88954a759a6d8db094d7291490136cb3ef07878ad093086c15ba62604e67fa5
```

On 4 December 2026, the local signed candidate’s size and SHA-256 matched this handoff and its local `SHA256SUMS.txt`. Android `apksigner verify --verbose --print-certs` succeeded with APK Signature Scheme v3 and the certificate fingerprint above. The APK was not uploaded. These checks do not establish source correspondence, dependency compliance or phone compatibility.

## Release gates

- [x] Confirm the existing public repository is `krishn4w/Youplay` and preserve its chosen MIT license.
- [x] Check the local signed candidate’s size, file checksum, v3 signature and public certificate fingerprint.
- [ ] Recover and inspect `Youplay-1.0.0-Public-Release-Kit.zip`, including source, original logo, notices and real build documentation.
- [ ] Review source, scripts and configuration for secrets, signing material and generated artifacts before committing them.
- [ ] Review all third-party licenses and required corresponding-source/build materials; preserve notices and confirm required distribution assets.
- [ ] Verify the source/build relationship to the exact signed candidate and record the actual build and test results.
- [ ] Test the exact signed candidate identified above on a real phone: installation, library launch, ZIP/RAR/folder imports, game playback and save/reload. Record phone model, Android version, results and APK SHA-256.
- [ ] Confirm public/private installs and restored saves where applicable. A successful private-build test does not satisfy the public-candidate test.
- [ ] Obtain explicit maintainer approval before creating a tag or publishing a release.

## Assets after approval

Attach to GitHub Releases, not to the Git source tree:

- The tested, owner-signed `Youplay-1.0.0-arm64.apk`.
- `SHA256SUMS.txt` matching that exact APK.
- Any dependency/source materials required by the completed distribution review.

Never publish an unsigned APK, keystore, signing password, private key or test signing key. If the candidate bytes change, recompute checksums, verify signing and repeat the exact-candidate phone test before approval. Add a README download action only after verifying a real published release and its assets.
