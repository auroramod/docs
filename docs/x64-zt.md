---
sidebar_label: "Get started with x64-zt"
---

# Get started with x64-zt

x64-zt reads and builds Call of Duty fastfiles (`.ff` zones). It dumps assets, builds new zones, and converts assets and maps from one game to another.

You can use it in two ways:

- **[x64-zt-gui](#use-the-gui) (recommended)**, a official x64-zt GUI wrapper including quality-of-life tools
- **[x64-zt](#commands)**, which is by using `zonetool.exe` in command line

:::note
x64-zt is in development and **is expected to have problems**. If you get stuck, [you can join our Discord server](http://auroramod.dev/discord). *PLEASE* do not go making your own version just to fix one issue that could help everyone!
:::

## Use the GUI

### 1. Install

1. Download x64-zt-gui for your system:
   - [Windows](https://github.com/auroramod/x64-zt-gui/releases/latest/download/x64-zt-gui.exe)
   - [Ubuntu and Debian](https://github.com/auroramod/x64-zt-gui/releases/latest/download/x64-zt-gui-ubuntu-x86_64)
   - [Arch Linux](https://github.com/auroramod/x64-zt-gui/releases/latest/download/x64-zt-gui-arch-x86_64)
   - [macOS (Apple Silicon)](https://github.com/auroramod/x64-zt-gui/releases/latest/download/x64-zt-gui-macos-arm64)
2. Open it. On Linux and macOS, run `chmod +x` on the file first.
3. At **Install as app?**, select **Install** to add it to your system, for example to the Windows Start menu. Select **Not now** to run the file as it is. You can install it later in **Settings > About**.
4. **Set up** downloads the latest x64-zt develop build (about 132 MB) and finds your Steam games. Set the folder of any other game that you have.
5. Select **Next** for a short tutorial, or **Skip tutorial**. You can start it again in **Settings > About**.

![The Setup window with the x64-zt download and the game folders](/img/x64-zt-gui/setup.png)

![The first of 7 tutorial steps, at the game tabs](/img/x64-zt-gui/tour.png)

### 2. Port a map

This example ports the Advanced Warfare map `mp_prison` to Modern Warfare Remastered (H1). The same steps work for each pair of games that the target list shows.

#### Set the game folders

Open **Settings > Game folders**. Set the folder of the source game and of the target game. The **Setup** window of the first start does this too.

![Settings with the S1 and H1 game folders outlined](/img/x64-zt-gui/folders.png)

#### Export the map

1. Select the tab of the source game.
2. Select the map zone in the `zone` folder of the tree.
3. Select the target game in the list below **Export**. To dump only, keep **Dump only**.
4. Click **Export**.

![The AW tab, mp_prison.ff, the target list and Export, numbered as in the steps](/img/x64-zt-gui/select.png)

![The target list, with Convert to H1 outlined](/img/x64-zt-gui/convert.png)

**Generate CSV** writes the list of assets that a build needs. It is on by default. Keep it on, especially for maps.

**Auto Convert** dumps the zone, moves it to the target game and builds it there. You can use it only with a target game, not with **Dump only**.

#### Build the zone

When the export is complete, the app opens the target tab and selects the new CSV in `zone_source`. The log shows each step, warning and error. You can stop a run at any time.

Click **1. Build Zone**. With **Move to Usermaps** on, the map goes into the `usermaps` folder.

![The H1 tab after the export, with the new CSV and Build Zone outlined](/img/x64-zt-gui/exported.png)

#### Run the map

1. Select the map in the `usermaps` folder of the tree.
2. Click **2. Compile Reflections**. The game opens, captures what shiny surfaces reflect, then closes.
3. Build the zone again, so that the reflections show in game. **Rebuild after reflections** does this for you.
4. Click **3. Run Selected Map**. This needs the mod client of the game, for example h1-mod for H1.

![The H1 tab after the build, with the map in usermaps and Run Selected Map outlined](/img/x64-zt-gui/built.png)

### More tools

Right-click a file to build, edit, copy or delete it. Hold the pointer over an option to see what it does.

![The right-click menu of a zone CSV](/img/x64-zt-gui/treemenu.png)

| Tool | Use |
| --- | --- |
| Find asset | Search for an asset by name, and see which zone holds it |
| Dump map | Dump a map with all the zones that it loads |
| Quick port weapon | Coming soon. It is experimental (IW7 to IW8 only) and off for now. Support for many more games comes very soon |
| [Build transient zones](#transient-zones) | Load H1 weapon models only when a player needs them |
| Verify zone, List assets, Generate CSV | Check a zone or list its contents |
| Clear build cache | Force a full rebuild |

![The Tools menu](/img/x64-zt-gui/tools.png)

![The Find Asset window with results for solar](/img/x64-zt-gui/assets.png)

### Transient zones

A transient zone is a small fastfile that holds one weapon model. The game loads it when a player has the weapon, and frees it when no player needs it. A mod with many weapons then uses much less memory. The tool supports H1 multiplayer.

1. Put your weapons in a mod CSV in `zone_source`, for example `mod.csv`. Put the weapon, model, surface, material and image files in `zonetool`, as for a usual build.
2. Open the H1 tab.
3. Right-click the CSV and select **Build transient zones**.
4. Read the list. It shows which models of each weapon become transient. **Build** stays off while a weapon file is missing.
5. Select **Build**.
6. Copy all the files that the log names to your mod folder. Always ship them together.

The tool does not change your CSV or your weapon files. It replaces zones of the same name in the `zone` folder of the game. To go back to a usual build, click **1. Build Zone**.

Limits:

- Your client must load `override/` rawfiles and accept the 1.15 zone list. The `1.04-latest` branch of h1-mod does both.
- Put all the transient weapons of a mod in one CSV.
- Attachment models stay in the main zone.
- A view model zone can be 10.1 MB at most, and a world model zone 8.8 MB.

### Updates and uninstall

- x64-zt updates itself when the app opens. The app checks at most once an hour.
- **Settings > x64-zt** has **Check for updates** and the **Automatic updates** switch.
- To use your own `zonetool.exe`, select it there with the folder button. The app never updates that file.
- x64-zt-gui does not update itself. To update an installed copy, download the newer file, open it and select **Replace**. Your settings stay.
- On Windows, uninstall it from the list of installed apps. This also removes its settings and the x64-zt build that it downloaded.

## Supported games

| Codename | Game | Dump | Build | Maps | Weapons |
| --- | --- | :-: | :-: | :-: | :-: |
| IW3 | Call of Duty 4 | ✅ | ❌ | ❌ | ❌ |
| IW5 | Modern Warfare 3 | ✅ | ❌ | ❌ | ❌ |
| IW6 | Ghosts | ✅ | ✅ | ✅ | ✅ |
| S1 | Advanced Warfare | ✅ | ✅ | ✅ | ✅ |
| H1 | Modern Warfare Remastered | ✅ | ✅ | ✅ | ✅ |
| H2 | MW2 Campaign Remastered | ✅ | ✅ | ✅ | ✅ |
| S2 | WWII | ✅ | ✅ | ✅ | ✅ |
| IW7 | Infinite Warfare | ✅ | ✅ | ✅ | ✅ |
| IW8 | Modern Warfare (2019) | ✅ | ✅ | ✅ | ✅ |
| IW9 | Modern Warfare II | ✅ | ⚠️ | ⚠️ | ⚠️ |
| JUP | Modern Warfare III | ✅ | 🧪 | 🧪 | 🧪 |
| S4 | Vanguard | ✅ | ✅ | ✅ | ⚠️ |
| T7 | Black Ops III | ✅ | ⚠️ | ❌ | ❌ |
| T9 | Black Ops Cold War | 🧪 | ❌ | ❌ | ❌ |
| T10 | Black Ops 6 | ✅ | 🧪 | 🧪 | 🧪 |
| SAT | Black Ops 7 | ✅ | 🧪 | 🧪 | 🧪 |

✅ works, ⚠️ partial, 🧪 experimental, ❌ no support. A T7 build can only relink assets that x64-zt dumped from T7 zones.

## Conversion map

Each arrow is one conversion. You can chain them: convert to one game, build, then convert again. S1 → S2 and S1 → H2 go through H1.

![x64-zt conversion graph between all supported games](/img/conversion/conversion.svg)

## Game conversion support

- **CoD4, MW2, MW3:** to IW6 and H1 works. To IW7 is partial. See [map porting](map-porting-iw5).
- **Remastered games:** H1 is the hub. See [map porting](map-porting-s1).
- **IW7 → IW8:** works for maps. Weapons are experimental. See [weapon porting](iw7-to-iw8-weapon).
- **IW8 1.64+ → 1.20:** works well for maps. See the [backport guide](iw8-backport).
- **Partial:** IW8 → IW7, T7 → IW7, S4 → IW8, IW8 → IW9, S2 → H1, H1 → IW7.
- **Experimental:** IW9 → JUP → T10 → SAT, and T9 → IW8.

For open work, see the [GitHub issues](https://github.com/auroramod/x64-zt/issues).

## Commands

The GUI runs `zonetool.exe` for you. You can also run it yourself. Download the [develop build](https://github.com/auroramod/x64-zt/releases/tag/develop-latest), and run it in the game folder:

```bash
zonetool.exe dumpzone mp_shipment
zonetool.exe dumpmap mp_greenband --target h1
zonetool.exe buildzone my_mod
```

| Command | Result |
| --- | --- |
| `dumpzone <zone>` | Writes the zone to `dump/<zone>/` |
| `dumpmap <map>` | Dumps a map with all the zones that it loads. H1, H2, IW6 and S1 |
| `dumpasset <type> <name> <zone>` | Dumps one asset to `dump/assets/` |
| `listzone <zone>` | Lists the assets of a zone |
| `verifyzone <zone>` | Checks that x64-zt can read the zone |
| `generatecsv <map>` | Writes `zone_source/<map>.csv` |
| `buildzone <name>` | Builds `zone/<name>.ff` |

Add `--target <game>` to a dump to convert it. Run `zonetool.exe -h` to see all commands and options.

:::danger
`buildzone` replaces a zone that has the same name. Back up stock zones, or use a new name.
:::

### Running from another folder

Give the game and its folder:

```bash
zonetool.exe -game h1 -path "D:\Games\MWR" dumpzone mp_shipment
```

Use `-target_path <folder>` for the folder of the target game.

## Build a mod

```
<game folder>/
├── zone_source/my_mod.csv     the asset list
├── zonetool/my_mod/           your asset files, same paths as a dump
├── zonetool_paths/            shared asset folders (optional)
└── zone/my_mod.ff             the result
```

Each CSV line is one asset:

```
material,compass_map_mp_template
rawfile,maps/mp/mp_template.gsc
weapon,turret_minigun_mp
```

A dump CSV is the best start. Copy it and remove the lines that you do not need. Then [load the mod](loading-mods) or [the usermap](loading-usermaps).

## Asset listings

A listing shows which zone holds each asset. **Find asset** in the GUI uses these listings.

[IW6](/assets/listing/iw6_asset_listing.zip) ·
[S1](/assets/listing/s1_asset_listing.zip) ·
[H1](/assets/listing/h1_asset_listing.zip) ·
[H2](/assets/listing/h2_asset_listing.zip) ·
[S2](/assets/listing/s2_asset_listing.zip) ·
[IW7](/assets/listing/iw7_asset_listing.zip) ·
[IW8 1.20](/assets/listing/iw8_asset_listing.zip) ·
[IW8 1.67](/assets/listing/iw8_167_asset_listing.zip) ·
[IW9](/assets/listing/iw9_asset_listing.zip) ·
[JUP](/assets/listing/jup_asset_listing.zip) ·
[T10](/assets/listing/t10_asset_listing.zip) ·
[SAT](/assets/listing/sat_asset_listing.zip) ·
[S4](/assets/listing/s4_asset_listing.zip)

## Build from source

x64-zt needs Visual Studio 2022:

```bash
git clone --recurse-submodules -b develop https://github.com/auroramod/x64-zt.git
cd x64-zt
tools\build.bat h1
```

Replace `h1` with your games, for example `h1+iw7`, or `all`.

x64-zt-gui needs [Rust](https://rustup.rs/) 1.87 or newer:

```bash
git clone https://github.com/auroramod/x64-zt-gui.git
cd x64-zt-gui
cargo build --release
```
