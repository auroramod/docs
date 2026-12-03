---
sidebar_label: "Backport (IW8 1.64+ -> 1.20)"
---

# Backport (IW8 1.64+ -> 1.20)

:::warning
The IW8 backport is **experimental**. It was proven on the map **Crash** (`mp_crash2`). Other maps can need more work, and weapons and vehicles are not converted yet (see [Known issues](#known-issues)).
:::

This guide takes a map from **Call of Duty: Modern Warfare (2019), version 1.64.5 to 1.69**, and builds it for **version 1.20.4**. 1.20.4 is the developer build that the replay client (`game_dx12_ship_replay.exe`) runs, so it is a stable exe to play custom maps on. We use Crash (`mp_crash2`) as the example. You can swap in any map.

New to x64-zt? Read [Zonetool Basics](x64-zt) first. It takes a few minutes and explains the folders used below.

## What you need

- **x64-zt 2** (`zonetool.exe`) from the [releases page](https://github.com/auroramod/x64-zt/releases/tag/develop-latest). Use the latest build, because the backport is still being improved.
- **Modern Warfare 2019 1.64.5 to 1.69** (the source, with the map you want)
- **Modern Warfare 2019 1.20.4** (the target)

:::note
x64-zt reads both versions directly. 1.20 reads from `Data/` (CASC storage). A 1.64+ install that has loose `.ff` files in its root folder works too. Each game needs the `oo2core_*_win64.dll` that ships with it.
:::

## Step 1: Setup x64-zt

Next to `zonetool.exe`, make a file called `zonetool.json`:

```json
{
  "paths": {
    "iw8": "D:/Games/Modern Warfare 1.67"
  }
}
```

Set the path to the **source** (1.64+) game. You give the 1.20 folder with `-target_path` in the next step. Use `/` instead of `\`.

## Step 2: Dump the map

A map is five zones. Dump each of them from the 1.64+ game. Open a terminal in the 1.64+ folder and run these commands, one after another:

```bash
zonetool.exe dumpzone techsets_mp_crash2 --target iw8 -target_path "D:\Games\Modern Warfare 1.20" -max_image_size 512
zonetool.exe dumpzone ww_mp_crash2 --target iw8 -target_path "D:\Games\Modern Warfare 1.20" -max_image_size 512
zonetool.exe dumpzone mp_crash2 --target iw8 -target_path "D:\Games\Modern Warfare 1.20" -max_image_size 512
zonetool.exe dumpzone eng_mp_crash2 --target iw8 -target_path "D:\Games\Modern Warfare 1.20" -max_image_size 512
zonetool.exe dumpzone srv_mp_crash2 --target iw8 -target_path "D:\Games\Modern Warfare 1.20" -max_image_size 512
```

| Zone | What it holds |
| --- | --- |
| `<map>` | The map: world, collision, models, effects and sounds |
| `techsets_<map>` | The techsets, shaders and materials |
| `ww_<map>` | Worldwide assets |
| `eng_<map>` | English assets, such as the callout text |
| `srv_<map>` | Server assets, such as entities |

:::tip
The main zone is large, therefore the Crash dump takes about 14 minutes. 1.20 can load about 2 GB per zone, so keep `-max_image_size` low (`512` worked for Crash) if the build is too big.
:::

## Step 3: Build it for 1.20

Switch to your **1.20** folder. If you want, put a copy of `zonetool.exe` there. For each zone, copy the dumped files from the 1.64+ folder and build:

1. Copy `dump/<zone>/` of the 1.64+ folder to `zonetool/<zone>/` of the 1.20 folder.
2. Copy the zone CSV from `dump/` to `zone_source/<zone>.csv`.
3. Run `buildzone` with `-uncompressed`. The replay client needs stored zones.

```bash
zonetool.exe buildzone mp_crash2 -uncompressed
zonetool.exe verifyzone zone/mp_crash2
```

Do this for all five zones. `verifyzone` re-reads the zone and checks that it is whole. If it prints no errors, the build is good.

Copy the `.sabs` files from `dump/<zone>/soundbank/` too. The sound bank does not load without them.

:::danger
`buildzone` writes into a new `zone/` folder in your Modern Warfare folder. IW8 **fails to start** when that folder exists. Move the zones out right after the check, then delete the empty `zone/` folder.
:::

## Step 4: Put it in the replay client

As of now, *a proper IW8 client does not exist for modding and playing servers.* As much as Aurora would like to do this, it is not within our interest of maintaining and make work. Therefore, a client **only meant for modding and experimentation** is forked with more patches on top. [You can view the Source Code of the client here](https://github.com/mjkzy/iw8-replay-experiments). 

iw8-replay-experiments loads custom maps from `mods/mw120r/maps/<map id>/`. Put the five zones and a `map.json` there, and put the `.sabs` files in `mods/mw120r/weapons/`.

To avoid a name clash with the 1.20 install, give your map a new id (for example `mp_crash2zt`) with `rename` rows in the CSV, and name the sound bank zone after it.

## Known issues

- **Weapons and vehicles are not converted.** The 1.64+ layouts are only read, so a map that needs a new weapon or vehicle uses stock 1.20 ones.
- **About 122 of 963 Crash techsets have no 1.20 build.** The closest 1.20 permutation is used, and the dump prints a warning for each. A material can look a little different but barely suffer any loss.
- **Some sounds are missing.** A few streamed and loaded sounds have no source in the 1.64+ files.
- **Not every step is tested in game.** Crash plays in 1.20 with working audio. Other maps are not yet tested.
