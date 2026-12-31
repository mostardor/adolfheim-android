# Build information

Technical data of the port's builds. The build files themselves are not in this repository.
**Português:** os dados técnicos das builds do port. Os arquivos das builds não estão neste repositório.

## Settings (all versions)

| Item | Value |
|---|---|
| Engine | Unity 6000.3.27f2 (the original game uses 6000.3.25f1) |
| Package name | `com.adofaiport.personal` (does not replace the official app) |
| Scripting backend | IL2CPP, minimal managed stripping |
| Architecture | ARM64 (arm64-v8a) |
| Minimum Android | 8.0 (API 26) |
| Graphics APIs | Vulkan, then OpenGL ES 3 |
| Orientation | Landscape (both sides) |
| Packaging | Single APK since 0.3.2 (APK + OBB up to 0.3.1) |
| Unity splash screen | Off |
| Original-game check | Optional build setting (`ADOFAI_REQUIRE_OFFICIAL`) |

Level folder on the device: `Android/data/com.adofaiport.personal/files/Worlds`.

## Builds

### 0.4.3 — 2026-12-30

| File | Size | SHA-256 |
|---|---|---|
| APK | 468,743,904 bytes (447.0 MiB) | `30cfaecd554016480172628a67f7e361c7de8617a37139abe74cc45e53b43ffd` |

- Single APK, no OBB; Neo Cosmos DLC bundles not included
- Launcher: themes, install queue, level details, installed levels, play time and ranking, announcements
- Partial update from 0.4.2: 46,405,389 bytes, in the `updates` pre-release
- Version name 0.4.3, version code 1; package `com.adofaiport.personal`
- Original-game check: off
- Build result: succeeded (Unity 6000.3.27f2, IL2CPP)
- Tested on: POCO F7 — installed over 0.4.2; Workshop download, install and delete, level details, announcement, Steam hours
  and theme switching were used on the device, and the game menu opened

### 0.4.2 — 2026-12-27

| File | Size | SHA-256 |
|---|---|---|
| APK | 468,686,860 bytes (447.0 MiB) | `504afb810c81e8103c12518f73257538e760909825bcbf882a676b4e5580b3cd` |

- Single APK, no OBB; Neo Cosmos DLC bundles not included
- Launcher: new look, partial updates, backup, Steam Workshop and Neo Cosmos download (experimental, JavaSteam 1.8.0, MIT)
- Version name 0.4.2, version code 1; package `com.adofaiport.personal`
- Original-game check: off
- Build result: succeeded (Unity 6000.3.27f2, IL2CPP)
- Tested on: POCO F7 — installed over the previous build; launcher tabs (portrait and landscape) and the game menu opened. The
  Neo Cosmos download and portal worked in the previous 0.4.2 build; its levels were not played to the end before publishing

### 0.4.1 — 2026-12-11

| File | Size | SHA-256 |
|---|---|---|
| APK | 457,483,257 bytes (436.3 MiB) | `42462ac8e30db4fcdedb69aae2f58701b2fe70ed854a6a42269506a2bee22f70` |

- Single APK, no OBB; Neo Cosmos DLC bundles not included
- Launcher: background notification service (answers and new versions), new Community screens
- Version name 0.4.1, version code 1; package `com.adofaiport.personal`
- Original-game check: off
- Build time: about 10 minutes (Unity 6000.3.27f2, IL2CPP). Result: succeeded. Unity's summary counts 19 logged
  errors; none are compile errors.
- Tested on: POCO F7 — installed over 0.4.0; the new screens and notifications were not exercised before publishing

### 0.4.0 — 2026-12-06

| File | Size | SHA-256 |
|---|---|---|
| APK | 457,473,401 bytes (436.3 MiB) | `f924e13f6ce4dde6758e2f7e5f23a8d100f3bd9ad4c765f955360ca0e23d1409` |

- Single APK, no OBB; Neo Cosmos DLC bundles not included
- New launcher tabs (Workshop, Mods) and a Lua script mod engine (MoonSharp, sandboxed)
- Version name 0.4.0, version code 1; package `com.adofaiport.personal`
- Original-game check: off
- Build time: about 8 minutes (Unity 6000.3.27f2, IL2CPP). Result: succeeded. Unity's summary counts 19 logged
  errors; none are compile errors.
- Tested on: POCO F7 — the final APK was installed and the launcher flows were used on the device (Workshop download and
  install, import of a level without metadata, Mods tab)

### 0.3.4 — 2026-11-27

| File | Size | SHA-256 |
|---|---|---|
| APK | 456,876,136 bytes (435.7 MiB) | `1f8164073458190e88739bc22b27557434022350551b66ef49b14d2b4b8d0221` |

- Single APK, no OBB; Neo Cosmos DLC bundles not included
- Textures in ASTC only (the APK is 188 MB smaller than 0.3.3); the level editor's Japanese and Chinese fonts removed
- Version name 0.3.4, version code 1; package `com.adofaiport.personal`
- Original-game check: off
- Build time: about 9 minutes (Unity 6000.3.27f2, IL2CPP). Result: succeeded. Unity's summary counts 19 logged
  errors; none are compile errors (for example "Script error: OnParticleUpdateJobScheduled").
- Tested on: POCO F7 — the final APK was installed over the debug build and opened; the same code, in debug builds, was
  played on the device (AR-X Libertas on autoplay, online screen, pause menu, back button)

### 0.3.3 — 2026-11-21

| File | Size | SHA-256 |
|---|---|---|
| APK | 645,097,799 bytes (615.2 MiB) | `4c25dd67904677f1a07699d7ba1a861b4fdf84b2761ea3a9e1559b2973ed5e36` |

- Single APK, no OBB; Neo Cosmos DLC bundles not included
- Version name 0.3.3, version code 1; package `com.adofaiport.personal`
- Original-game check: off
- Build time: about 11 minutes (Unity 6000.3.27f2, IL2CPP). Result: succeeded. Unity's summary counts 19 logged
  errors; none are compile errors (for example "Script error: OnParticleUpdateJobScheduled").
- Tested on: not played through on a device yet

### 0.3.2 — 2026-11-11

| File | Size | SHA-256 |
|---|---|---|
| APK | 645,074,075 bytes (615.2 MiB) | `e728cd33b7a5736780da1133a9af56d6cf8f602eb32ec71fbbfbb352453f976e` |

- Single APK: no OBB (the `splitApplicationBinary` build setting is off)
- Neo Cosmos DLC bundles are not included (about 138 MB less than 0.3.1)
- Version name 0.3.2, version code 1
- Original-game check: off
- Build time: about 6 minutes (Unity 6000.3.27f2, IL2CPP), no build errors reported
- Tested on: POCO F7 — installed over 0.3.1 and opened without the OBB; the notice for DLC levels and the online changes were not played through yet

### 0.3.1 — 2026-11-11

| File | Size | SHA-256 |
|---|---|---|
| APK | 81,614,053 bytes (77.8 MiB) | `0a84d6e7d9a150729e42ee426face0946ee6fb454986d010f1eeb20914230ac0` |
| OBB | 686,065,691 bytes (654.3 MiB) | `401a70166f2233d7586766daccf8670f7e307730d98c2b9d506ed4274df7618e` |

- Version name 0.3.1, version code 1 (kept at 1 on purpose: it is part of the OBB file name)
- Original-game check: off
- Build time: about 8 minutes (Unity 6000.3.27f2, IL2CPP)
- The OBB changed since 0.3.0: replace it when updating
- Tested on: POCO F7 (not tested on the device for the changes of this version yet)

### 0.3.0 — 2026-11-10

| File | Size | SHA-256 |
|---|---|---|
| APK | 81,598,737 bytes (77.8 MiB) | `b14f9fdae7e5b877e255db8afef38f604d120d8d3d4993a207a83b533812e0b6` |
| OBB | 686,059,738 bytes (654.3 MiB) | `fc97835b31e7706f10697cbd071b6f3b5ed2cdbd5c7483405c8e4e4be53f401d` |

- Original-game check: off
- Tested on: POCO F7
- The OBB content did not change since 0.2.0 (built on 2026-11-09)

### 0.2.0 — 2026-11-09

- Sizes and checksums were not recorded
- Tested on: POCO F7

### 0.1.0 — 2026-11-08

- APK about 80 MB, OBB about 686 MB; checksums were not recorded
- First build takes about 12 minutes (IL2CPP compiles about 8,400 C++ files)
- Tested on: POCO F7

## Notes on the port

- Shaders: the game's shaders were rebuilt for Android with `#pragma target 3.5` (OpenGL ES 3 has no Shader Model
  4.0). The four `Framebuffer` blend-mode shaders are approximations.
- Timing: simultaneous level events are ordered with a 10 µs tolerance, so IL2CPP/ARM64 keeps the same order as the
  original game.
- Input: the desktop keyboard hook is disabled on Android; touch uses the game's own mobile input path.
- Rendering: the world is drawn to a render texture with an adjustable scale; the UI stays at native resolution.
