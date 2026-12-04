# Youplay 1.0.0 — release draft

Proposed expanded notes for the existing [1.0.0 release](https://github.com/krishn4w/Youplay/releases/tag/1.0.0). This file does not update its live description or assets. The source kit has been supplied; source publication and full third-party distribution review remain pending. Any further release changes require explicit maintainer approval.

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

On 4 December 2026, the local signed candidate’s size and SHA-256 matched this handoff and its local `SHA256SUMS.txt`. Android `apksigner verify --verbose --print-certs` succeeded with APK Signature Scheme v3 and the certificate fingerprint above. GitHub’s metadata for the uploaded APK independently reports the same size and SHA-256. The existing release and tag were created outside this documentation PR; no APK was uploaded by this PR.

The maintainer confirmed on 4 December 2026 that the exact public APK passed installation, imports, gameplay and save/reload on a phone. This is an owner-reported result; device details and individual import-format results were not supplied. Source correspondence and third-party distribution review remain unverified.

## Release gates

- [x] Confirm the existing public repository is `krishn4w/Youplay` and preserve its chosen MIT license.
- [x] Check the local signed candidate’s size, file checksum, v3 signature and public certificate fingerprint.
- [x] Verify the published APK’s GitHub-reported size and SHA-256 match the signed local candidate.
- [x] Obtain maintainer confirmation that the exact public APK passed installation, imports, gameplay and save/reload on a phone.
- [x] Receive `Youplay-1.0.0-Public-Release-Kit.zip`, including source, original logo, notices and build documentation.
- [ ] Publish the reviewed source and verified build documentation separately from this presentation update.
- [ ] Review source, scripts and configuration for secrets, signing material and generated artifacts before committing them.
- [ ] Review all third-party licenses and required corresponding-source/build materials; preserve notices and confirm required distribution assets.
- [ ] Verify the source/build relationship to the exact signed candidate and record the actual build and test results.
- [ ] Record phone model, Android version and the individual import formats covered, alongside the APK SHA-256 and confirmed test results.
- [ ] Confirm public/private installs and restored saves where applicable. A successful private-build test does not satisfy the public-candidate test.
- [ ] Obtain explicit maintainer approval before any further tag, release or asset changes.

## Release asset checklist

The live release was inspected on 4 December 2026. Additional approved assets belong in GitHub Releases, not the Git source tree:

- [x] `Youplay-1.0.0-arm64.apk`: uploaded; its GitHub-reported digest matches the tested, signed local candidate.
- [ ] `SHA256SUMS.txt`: available locally but absent from the live release at inspection.
- [ ] Any dependency/source materials required by the completed distribution review: requirements remain undetermined until the kit is reviewed.

Never publish an unsigned APK, keystore, signing password, private key or test signing key. If the candidate bytes change, recompute checksums, verify signing and repeat the exact-candidate phone test before approval. The README download action points to the inspected release containing the matching signed APK.
