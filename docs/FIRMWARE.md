# Firmware releases

This repository publishes compiled firmware and the metadata the flasher needs.
Every artifact is pinned by SHA-256 in the catalog and verified before any write.
Here are the current releases per device and the history of what has been
published.

Each device carries a catalog channel: `stable` for a round the owner has
validated on hardware end to end, `candidate` for a freshly published round that
is still awaiting that pass.

## Waveshare T147 LoRa DualBoot — WadaMesh + Meshtastic + OTA

Release: **2026-12-05** · catalog channel: **candidate**.
WadaMesh `v1.18.0.1-touch`; Meshtastic `2.8.4.0ec0660`; Loader `OneTouch-20261115`.

| Artifact | Slot | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `wadamesh-2c402facfa1afc41.bin` | `0x1a0000` | 3667632 | `2c402facfa1afc41e8ac23e97b1af28f501a829cf320d5d445cffe20051b6ec6` |
| `meshtastic-d59231c1916e4053.bin` | `0x520000` | 3826128 | `d59231c1916e405346a7ff4cd22ca24dc8ea45566ea7c67e348430f7bdf02e2a` |
| `partitions-ota-v2.bin` | `0x8000` | 4096 | `c7e60fcb1a19ecb84df674a908c8e48744e3f5fb8a81fa19fb4f341b07db4cfa` |
| `loader-61abe67bcdcf3da0.bin` | `0x20000` | 1288320 | `61abe67bcdcf3da0ff0a2df8af4756c18d11b4b7f0ed5c472384edfc47a06869` |
| `APE-T147-LoRa-DualBoot-OTA-20261205-79ff1ab92229fae8.factory.bin` | `0x0` | 16777216 | `79ff1ab92229fae8e4a6233856ed62512857fb74918163ddfd4a1a3d3f6621b6` |

- USB Update writes WadaMesh and Meshtastic. The loader is unchanged.
- Layout `ape-t147-dualboot-ota-v2`; the installed partition sector is checked before each USB update.
- The signed Wi-Fi OTA feed remains available from the loader menu.
  Feed: `https://projectsape.github.io/ape-firmware-center/firmware/t147-dualboot/update`
  — one operation at a time, manual Test and Confirm.


External GPS defaults: enabled in both apps, ESP32 RX44/TX43 at 9600 baud. Includes Meshtastic generic NMEA detection. Updates preserve saved settings.

## Waveshare T147 NoLoRa — Meshtastic

Release: **2026-12-05** · catalog channel: **candidate**.
Meshtastic `2.8.4.0ec0660`.

| Artifact | Slot | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `meshtastic-c60795217a56170d.bin` | `0x10000` | 3792224 | `c60795217a56170d93e99fe1f2e69e8794a198461d489c0031f4837a0211770c` |
| `T147-NoLoRa-20261205-143db9148ba0919a.factory.bin` | `0x0` | 3857760 | `143db9148ba0919a00ea356a80f5aca556e7e2a260c3032fd72c724a7255b609` |
| `T147-NoLoRa.littlefs.bin` | `0xC90000` | 3538944 | `2025b200ef42e636a5258f8db9f734a855dfb91a8a36c3c2bbdc5ea2f0ce92c6` |

- USB Update writes the application at `0x10000`, preserving NVS and the filesystem.
- This target has no partition-table guard. Update requires an existing compatible NoLoRa installation; chip and flash capacity alone do not prove the installed layout.

## Heltec V4 DualBoot with OTA

Release: **2026-12-05** · catalog channel: **candidate**.
Meshtastic `2.8.4.0ec0660`; MeshCore `v1.18.0`; Loader `UIv4.6-20261115`.

| Artifact | Slot | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `meshcore-9a0f955e6e21a98e.bin` | `0x1a0000` | 1707200 | `9a0f955e6e21a98ea761435581a07e697c502f3cfc4d5ca7d7b6f7cc4b20dab9` |
| `meshtastic-5cc6474e6e8186ee.bin` | `0x3a0000` | 2327488 | `5cc6474e6e8186eec4b275dcc9cd972cce5da712f13f3ffc9f218e27ad1ff9bb` |
| `partitions-ota-v1.bin` | `0x8000` | 4096 | `23353614a32bd5d4213e986be966c09076ba94232b740097d2f9089f89779ba1` |
| `loader-546bd95c6d8bcf87.bin` | `0x20000` | 1161472 | `546bd95c6d8bcf87d40ee273b2d19793978060e3b2876ef7b1eefac8f51ec4d1` |
| `APE-Heltec-V4-DualBoot-OTA-20261205-97d7c1be50caae11.factory.bin` | `0x0` | 16777216 | `97d7c1be50caae11f0a6acc4f6892d9a214e2e764bafdd08dbcb429da60372ca` |

- USB Update writes MeshCore and Meshtastic. The loader is unchanged.
- Layout `ape-heltec-v4-dualboot-ota-v1`; the installed partition sector is checked before each USB update.
- The signed Wi-Fi OTA feed remains available from the loader menu.
  Feed: `https://projectsape.github.io/ape-firmware-center/firmware/heltec-v4/update`
  with schema-3 P-256 manifests. The loader pins the feed URL, embeds the public
  key and verifies TLS against the ISRG roots (X1/X2) — no plain HTTP, no fallback.

| partition | type | offset | size |
| --- | --- | --- | --- |
| nvs | data/nvs | 0x009000 | 0x006000 |
| otadata | data/ota | 0x00f000 | 0x002000 |
| loader_nvs | data/nvs | 0x011000 | 0x00f000 |
| loader | app/factory | 0x020000 | 0x180000 |
| meshcore | app/ota_0 | 0x1a0000 | 0x200000 |
| meshtas | app/ota_1 | 0x3a0000 | 0x300000 |
| core_fs | data/spiffs | 0x6a0000 | 0x4b0000 |
| tastic_fs | data/spiffs | 0xb50000 | 0x4b0000 |

## Heltec V3 DualBoot

Release: **2026-12-05** · catalog channel: **candidate**.
Meshtastic `2.8.4.0ec0660`; MeshCore `v1.18.0`; Loader `1.0.0`.

| Artifact | Slot | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `meshcore-bf360896455b39d1.bin` | `0xA0000` | 1681936 | `bf360896455b39d1b0455446164c5688a4934a1810fea4088a5f9410915a718c` |
| `meshtastic-8680d7944d9cbd69.bin` | `0x300000` | 2306624 | `8680d7944d9cbd696dbade43ade82574735b515391abf18dcad7bcb3ba437ee6` |
| `partitions-dualboot-8mb-v1.bin` | `0x8000` | 4096 | `136629b9345e7d6eec5352c12f20097c15d6f809852ecb629586ae0537517fde` |
| `loader.bin` | `0x20000` | 290976 | `3ba56a44e1d78c790f3850a4f99f82987fcec5789a68bc4e357b7353790b9bf4` |
| `APE-Heltec-V3-DualBoot-8MB-20261205-badf6bc2723656b7.factory.bin` | `0x0` | 8388608 | `badf6bc2723656b7c8d3bbad166ef1d82913e5b875d259ad06fe69f15d62544e` |

- USB Update writes MeshCore and Meshtastic. The loader is unchanged.
- The web guard `ape-heltec-v3-dualboot-8mb-v1` names the existing production 8MB table; it does not introduce a new on-device layout.
- Its reference is the exact 4096-byte sector at `0x8000` in the published factory. It contains loader `0x20000` / `0x80000` bytes, MeshCore `0xa0000` / `0x260000`, Meshtastic `0x300000` / `0x260000`, core_fs `0x560000` / `0x150000` and tastic_fs `0x6b0000` / `0x150000`.
- The table is compared during preparation and again at the write boundary; an unknown capacity, unreadable table or mismatching layout stops the update without erasing or writing.

## Signing and integrity

- The USB catalog is accompanied by `data/firmware-catalog.sig.json`. WebCrypto
  checks its ECDSA P-256/SHA-256 signature before the catalog is parsed or used.
  The public key is pinned in `src/catalog-signature.js` and is a key dedicated to
  the catalog, held apart from the per-device OTA keys so each anchor rotates on
  its own. No private key is shipped or stored in CI.
- The signed payload is the UTF-8 prefix `APE-FIRMWARE-CATALOG-V1\n` followed by
  the exact catalog file bytes. The signature uses base64-encoded raw `r || s`
  (64 bytes / IEEE P1363), not DER. Reformatting the JSON requires a new signature.
- This authenticates metadata against the bundled key, then SHA-256 authenticates
  each binary against that metadata. It is not protection against replacement of
  the web app itself and does not reject an older, correctly signed catalog.
- OTA manifests are schema 3 with DER P-256 ECDSA/SHA-256 signatures. The
  verification public key (`ota-public-key.pem`) is published per device; the
  private signing key is not in this repository.
- Only compiled binaries and operational metadata are published — firmware source
  is not hosted here. Third-party licenses: see `THIRD_PARTY_LICENSES.md`.

## Updating and rollback

- **UPDATE** writes the declared update partitions and never erases. **CLEAN
  INSTALL** erases the whole flash and writes the factory image.
- The loader slot is USB-only, written only when a release marks the loader
  changed; OTA never rewrites it.
- Previous immutable artifacts remain in the repository history. A USB rollback
  release must retain the installed layout, supply both applications and set
  `loaderChanged: true` if restoring the loader. Update is not a loader-only mode.
  Restoring an older factory is a clean install and erases configuration.

## Previous releases

T147 LoRa DualBoot:

- `Legacy-20261004` r2 — an image installed by the web flasher (raw bytes, no NVS
  write) now adopts its manifest identity instead of showing `CURRENT: Unknown`
  (`loader-513e1165…`, factory `…5d905f27…`).
- `Legacy-20261004` — selector UI refinement: elongated choices, camo title,
  larger OTA controls, pagination; no Ready labels (`loader-fee3a067…`, factory
  `…aaad8a43…`).
- `Legacy-20261003` — first Legacy publication (`loader-e5b92e8e…`, factory
  `…a9aa2d32…`).

Heltec V4:

- `UIv4.5c-20261010` — BACK is serviced before automatic OTA work; CANCEL while
  busy, BACK when idle, and cancelled exit does not relaunch a check. The loop-task
  stack is 16 KiB so entering OTA cannot trip the stack canary.
- `UIv4.4` — fixes the selector countdown expiring the instant BACK was pressed in
  OTA (an unsigned `millis()` underflow; signed deltas now, as in the T147).
- `UIv4.2` / `UIv4.3` — leaving OTA re-arms a fresh five-second countdown for the
  last application, surviving a residual button hold.
- `UIv4.1` — application cards simplified; the update check runs automatically.

## Publishing a release

1. Freeze the layout, loader, public key and unchanged applications; an
   application-only release reuses its exact accepted bytes.
2. Stage the factory, signed manifests, immutable binaries, metadata and catalog.
   For an application-only release, replace the slot in the current published
   factory — never reassemble from an older one — and update only that
   application's USB part and manifest.
3. Sign the finished catalog offline with
   `npm run sign:catalog -- /private/path/to/catalog-p256-key.pem`.
   Run all gates in `.github/workflows/deploy.yml`, including
   `npm run verify:catalog`, the flash-plan and OTA validators, rejection tests,
   checksums, `npm test`, `npm run build`, and signature/privacy/binary-only checks
   over `dist/`. Signing is never an automatic CI step.
4. Review the catalog diff; confirm other devices are unchanged.
5. Publish only with explicit approval; a green local run is not authorization.
6. After deployment, re-fetch the public catalog, catalog signature and OTA
   manifests; verify signatures, hashes and factory parity.
7. Acceptance test: a real HTTPS update with manual Test/Confirm on a board.
