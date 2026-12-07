# EEexx

**EEexx is a fork of [EEex](https://github.com/Bubb13/EEex) v1.3.1 (plus the unreleased `devel` commits) by
[Rhiyo](https://github.com/Rhiyo). Version: v1.3.1x.** The C++ side lives in
[Rhiyo/EEexx-InfinityLoader](https://github.com/Rhiyo/EEexx-InfinityLoader) (fork of Bubb13/InfinityLoader).

## What EEexx changes over EEex v1.3.1

### No launcher needed

A `version.dll` in the game folder starts EEex when the game is launched normally, so Steam's Play button, the
Steam overlay and other launchers work. `InfinityLoader.exe` still works too. Turn it off with `UseVersionProxy=0`
in `InfinityLoader.ini`.

- **Linux / Steam Deck (Proton):** Wine prefers its own `version.dll`, so tell it to use the game's copy once:
  `WINEPREFIX=<prefix> wine reg add 'HKCU\Software\Wine\AppDefaults\Baldur.exe\DllOverrides' /v version /t REG_SZ /d native,builtin /f`
  (the Steam prefix is `steamapps/compatdata/<app id>/pfx`; use the game's exe name).

### Rewritten frame pacing for uncapped FPS

Fixes [EEex#124](https://github.com/Bubb13/EEex/issues/124). The new `FramePacer` is tested with a simulated clock
in CI. Compared with upstream on the same simulated loop:

| Situation | Upstream v1.3.1 | EEexx |
|---|---|---|
| Game speed just after a 3 s stall (area load) | 70 ticks/s (fast-forward) | 30 ticks/s |
| Alt-tabbed, VSync off, no limit | 516 FPS | 30 FPS |
| FPS limit 141 | 139.9 FPS | 141 FPS |
| Display reports 1 Hz ("hardware default") | 1 FPS | 60 FPS |

Sleeps also use a high-resolution timer where Windows supports it, so less CPU is spent busy-waiting.

### Open upstream pull requests merged

| Pull request | Fix |
|---|---|
| [EEex#148](https://github.com/Bubb13/EEex/pull/148) + [InfinityLoader#19](https://github.com/Bubb13/InfinityLoader/pull/19) | ITEMANIM.2DA |
| [EEex#152](https://github.com/Bubb13/EEex/pull/152) + [InfinityLoader#21](https://github.com/Bubb13/InfinityLoader/pull/21) | Opcode 180 |
| [EEex#157](https://github.com/Bubb13/EEex/pull/157) + [InfinityLoader#26](https://github.com/Bubb13/InfinityLoader/pull/26) | Barbarian and mage multiclass item usability |
| [EEex#162](https://github.com/Bubb13/EEex/pull/162) + [InfinityLoader#32](https://github.com/Bubb13/InfinityLoader/pull/32) | Opcode 233 proficiency increments: Halberd crash, Axe written to the wrong stats, Long Sword subtraction, lost param3 |
| [EEex#167](https://github.com/Bubb13/EEex/pull/167) | Guard corpse sight and repeated death bookkeeping |
| [EEex#170](https://github.com/Bubb13/EEex/pull/170) | Keep selectors during event trigger evaluation |

The opcode 233 fix checks the game's code before patching it. If anything doesn't match, it prints
`Opcode 233 fix not installed` and leaves that part of the game unchanged instead of stopping EEex from starting.

### Bug fixes

**Slowdowns, crashes and memory errors**

- A Lua stack leak in opcode 403 (screen effects) when a mod's immunity function errors, and a debug stack dump that
  printed the whole leaked stack every frame, slowing the game down over time
  ([EEex#150](https://github.com/Bubb13/EEex/issues/150)).
- Other Lua stack leaks: `RegisterSlicedRect` could write past the end of the Lua stack, and every failed startup
  chunk or UI file left a value behind.
- A use-after-free when destroying UI templates.
- An out-of-bounds write from opcode 405 with an invalid button index.
- `EEex_SetUDGCFunc(nil, ...)` crashed the game.
- A malformed line in `function_names.db` crashed the game at startup.
- Opening the debug window twice ran two window threads.

**Gameplay and the Lua API**

- Item abilities after the first read the wrong memory (`EEex_Resource_GetItemAbility`, `CItem:getAbility()`).
- Ranged extra effects (opcode 249) overwrote the effect's flags instead of adding a bit to them.
- Creature data saved by mods: negative numbers came back wrong after loading (-200 loaded as 56).
- Saved object IDs could be corrupted by sign extension.
- `MatchObject` with a range of 65535 turned the range check off.
- Arguments that couldn't be passed as `false` because of `x or true`, missing nil checks when there is no visible
  area, and a few dozen accidental globals that could clash with other mods.
- `TryCatch`/`TryFinally`/`TryIgnore` dropped nil return values; a key-down with no key-up no longer leaves a key stuck.

**Uncapped FPS**

- Game logic froze for a few seconds after loading screens.
- Long scripted scrolls snapped instantly (integer overflow).
- Screen shake could divide by zero and always started at nearly the same point.

**Assembly hooks**

- A helper could call into Lua with the stack misaligned.
- Lua call arguments were written into the callee's reserved space.

**Loader**

- The pattern cache is only trusted after a complete, successful search. It is keyed on the exe's name, size and
  time, and each cached address is checked against the pattern's bytes before use.
- The loader never launches itself.
- Failures under Wine show a message instead of hanging or failing silently.
- Failed `DuplicateHandle`/`OpenProcess` calls and out-of-range pattern searches are checked.

### Building

The C++ side builds on GitHub's Windows runner on every push (Actions, "Build (Windows, MSBuild)"). EEex.dll and
LuaBindings also need Microsoft's D3DX headers. They have their own licence, so they are only built when you run the
workflow by hand and tick the licence box.

Mods that depend on EEex keep working: the installer is still `EEex.tp2` and the Lua API is unchanged.

---

# ![EEex Logo](EEex.png)

- [Overview](#overview)
- [Compatibility](#compatibility)
- [Download](#download)
- [Install Order](#install-order)
- [Installation](#installation)
- [Stability](#stability)
- [How EEex Works](#how-eeex-works)
- [Documentation](#documentation)

<h1>Overview</h1>
EEex is an executable extender for Beamdog's Enhanced Edition of the Infinity Engine. Its goal is to externalize certain parts of the engine to grant modders a greater degree of control over otherwise hardcoded mechanics.
<br>
<br>
EEex's core component does <b>not</b> make any gameplay changes itself – it merely enables other mods to do so. The installer provides additional <a href="https://eeex-docs.readthedocs.io/en/latest/Introduction/components.html">components</a> that make gameplay changes.
<br>
<br>
<br>
<h1>Compatibility</h1>
Operating systems:
<br>
<br>

| OS      | Compatibility | Notes             |
| ------- | ------------- | ----------------- |
| Windows | Full          | Native support    |
| Linux   | Partial       | Via Proton / Wine |
| MacOS   | Limited       | Via CrossOver     |

Game versions:

| Games                 | Engine Version | Compatible EEex Versions |
| --------------------- | -------------- | ------------------------ |
| BG:EE, BG2:EE, IWD:EE | v2.7           | ≥ v1.1.0                 |
| BG:EE, BG2:EE, IWD:EE | v2.6           | ≥ v0.9.0-alpha           |
| BG:EE, BG2:EE, IWD:EE | v2.5           | < v0.9.0-alpha           |

Dependencies:

- <a href="https://aka.ms/vs/17/release/vc_redist.x64.exe/">Microsoft Visual C++ Redistributable</a>
<br>
<h1>Download</h1>
The latest EEex version can be downloaded from the <a href="https://github.com/Bubb13/EEex/releases">Releases</a> page. The installer is located under the collapsible "Assets" menu.
<br>
<br>
A WeiDU installer has been intentionally omitted from the master branch to prevent it from being accidentally installed, as it contains work-in-progress features and is not guaranteed to be stable.
<br>
<br>
<br>

<h1>Install Order</h1>
EEex itself has no external mod dependencies, and thus can go anywhere in the install order.
<br>
<br>
There is one notable exception — certain storefronts, (notably Steam), distribute the Siege of Dragonspear DLC for BG:EE as a zip archive. This archive must be merged with the base game before any mods can be installed. In this case, <a href="https://github.com/Argent77/A7-DlcMerger/releases">DLC Merger</a> must be the first mod in the install order, (i.e. go before EEex).
<br>
<br>
It is generally good practice to place EEex near the beginning of the install order, as it needs to be installed before any mods that rely on it, or detect it to activate additional functionality.
<br>
<br>
<br>

<h1>Installation</h1>
EEex is distributed as a Gibberlings3 installer. After running the setup file, simply point it to your game directory and click "Install".
<br>
<br>

- Older versions of EEex are distributed without the Gibberlings3 installer. Extract the archive's contents into your game directory and run the setup file to install.

<b>Please note:</b> The game must be started using InfinityLoader.exe / EEex.exe after installation; any attempt to start the game using the vanilla executable will result in a crash. If InfinityLoader.exe fails to start, please ensure you have installed the latest <a href="https://aka.ms/vs/17/release/vc_redist.x64.exe/">Microsoft Visual C++ Redistributable</a>.
<br>
<br>
<br>

<h1>Stability</h1>
While crashes are extremely rare, they may still occur. If you encounter a crash, or a bug with EEex, please report the issue to <a href="https://github.com/Bubb13/EEex/issues">EEex's GitHub Issues page</a> or <a href="https://www.gibberlings3.net/forums/topic/41254-mod-eeex-v100">EEex's thread on Gibberlings3</a>.
<br>
<br>

When reporting, please:
- Upload:
  - WeiDU.log — This is in your game directory.
  - A save that exhibits the issue — Saves are found in `C:\Users\<user name>\Documents\<game folder>\save`. Zip the entire save folder.
  - (If applicable) The generated crash .dmp — This is usually found in `C:\Users\<user name>\Documents\Infinity Engine - Enhanced Edition\crash`.
    - Starting in EEex v1.0.0, crash dumps are instead saved to `<game folder>\InfinityLoader_Crash`.
- And:
  - Provide a series of steps that reproduce the issue.

<br>
<h1>How EEex Works</h1>
EEex uses a loader program to modify the game's executable after it has been placed into memory. The exact modifications depend on the version of EEex, and any installed mods that make use of EEex's capabilities.
<br>
<br>
Due to EEex's use of in-memory patching, antivirus solutions might flag InfinityLoader.exe / EEex.exe as a virus. This is a false positive.
<br>
<br>
<b>Please note:</b> The following links are <b>NOT</b> intended to be used for installing EEex. The loader programs are bundled with EEex and are automatically installed alongside it.
<br>
<br>

- <a href="https://github.com/Bubb13/InfinityLoader">InfinityLoader</a> — EEex versions ≥ v0.9.0-alpha
- <a href="https://github.com/mrfearless/EEexLoader">EEexLoader</a> (thanks mrfearless!) — EEex versions < v0.9.0-alpha

<br>
<h1>Documentation</h1>
EEex makes extensive use of the EE Lua environment, with most of its functionality implemented as Lua code. Features include new Lua functions, opcodes, scripting actions, triggers, and objects. Please see the <a href="https://eeex-docs.readthedocs.io/en/latest/">EEex Documentation</a> for an overview of EEex's features.
<br>
<br>
The above documentation is a work in progress. If you wish to contribute, visit the <a href="https://eeex-docs.readthedocs.io/en/latest/Community/contributing.html">contributing</a> page for details.
