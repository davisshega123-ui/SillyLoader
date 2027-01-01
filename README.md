# SillyLoader

The official SillyLoader repository — the loader app and the SillyMenu mod packs.

## Download
- **Loader:** `SillyLoader.apk` from the **Releases** tab (latest: `app-v1.0.0`, v1.0.0)
- **Mod packs** are downloaded and installed from inside the loader:
  Library -> pick a game -> Install & Start

## Activating the loader
The first time the app starts it shows **Activate** with a **Device code**
(`SLD-XXXX-XXXX-XXXX-XXXX`) for that headset.

1. Send the device code to the author — **gamer_.1001 (MrSillyBilly)** on Discord or GitHub.
2. You get a key back (`SILLY-XXXX-XXXX-XXXX-XXXX`).
3. Type it in once; the app remembers it.

A key is made from the device code, so it only works on the headset it was issued for.
Sharing a key does nothing: another headset has a different code and rejects it.

## Mod packs in this repository
| Game | Pack | Version |
|---|---|---|
| Gorilla Tag | SillyMenuGT | 2.0.0 |
| Lethal Ape | SillyMenuLA | 2.0.0 |
| Animal Company | SillyMenuAC | 2.0.0 |
| Scary Baboon | SillyMenuSB | 2.0.0 |
| Animal Rivals | SillyMenuAR | 2.0.0 |

Each pack is a release asset (`mods-2.0.0.zip`) under its `<game>-v2.0.0` tag with its size
and sha256 in `games.json`. A pack holds only what is needed to run it: `run.sh`, `libs/`
(payload + injector), `LICENSE` and third-party notices. Nothing is downloaded at runtime.

## Requirements
- A rooted Meta Quest (Magisk, KernelSU or SukiSU) with superuser granted to the loader
- The game you want to mod installed
- `SillyLoader.apk` installed and activated with your key

## Licence
Proprietary — (c) 2026 MrSillyBilly (gamer_.1001). All rights reserved.
See `LICENSE` — Licence Key Agreement (EULA): licensed, not sold; the key is the licence;
no copying, re-hosting, decompiling, rebranding or reusing any part without written permission.
