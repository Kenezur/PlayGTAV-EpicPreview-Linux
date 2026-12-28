# PlayGTAV-EpicPreview-Linux

A tiny wrapper that lets **Grand Theft Auto V Enhanced (Epic Games Store version) (should work with the original gta 5 as well)** launch through the **new official Epic Games Launcher Preview for Linux** (tested on 0.139.0, AppImage, GE-Proton 11-14).

Without it, the Rockstar Games Launcher opens but the game page only shows **"BUY NOW"**, because Epic ownership is not verified.

## Why it is needed

Two things go wrong when the Epic Preview launcher starts GTA V under Proton:

1. **Rockstar's launcher requires its parent process to be named exactly `EpicGamesLauncher.exe`.** Epic does not provide that process on Linux/Wine. (Credit: this was documented by the Heroic team, see [heroic-epic-integration](https://github.com/BananaWorks07/heroic-epic-integration).)
2. Epic passes `-eglv2apipath` as a **Linux path** (`/home/user/.local/share/com.epicgames.eglv2/api.json`), which is meaningless inside Wine. It needs to be `Z:\home\user\...`.

This project fixes both. It also sets `EOS_LAUNCHED_BY_EPIC=1` (Epic passes `0`); this part is optional, see below.

## How it works

```
Epic Launcher -> PlayGTAV.exe (wrapper) -> EpicGamesLauncher.exe -> PlayGTAVOriginal.exe -> Rockstar Launcher -> GTA 5 Enhanced
```

- `PlayGTAV.exe`: converts the API path, sets the env variable, then starts the helper. After `GTA5_Enhanced.exe` exits it closes the Rockstar Launcher so Epic does not stay stuck on "Running". Writes `wrapper_log.txt` (the auth exchange code is masked).
- `EpicGamesLauncher.exe`: runs its own arguments as a new command and waits. Nothing else.

Both are a few dozen lines of C. Read them: `wrapper.c`, `epic.c`.

## Install

1. Download the files from [Releases](../../releases).
2. In your GTAVEnhanced folder, rename the original `PlayGTAV.exe` to `PlayGTAVOriginal.exe`.
3. Copy `PlayGTAV.exe` and `EpicGamesLauncher.exe` into the RDR2 folder.
4. Close every Rockstar/Wine process first (`pkill -fi rockstar; pkill -f wineserver`), then launch the game from the Epic Launcher.

Note: "Verify/Repair" in Epic will restore the original `PlayGTAV.exe`. Redo the steps after repairing.

## Options (empty marker files in the game folder)

- `wrapper_nopath.txt`: disable the API path conversion.
- `wrapper_noeos.txt`: do not set `EOS_LAUNCHED_BY_EPIC`.
- `wrapper_noclose.txt`: do not close the Rockstar Launcher after the game exits.

## Troubleshooting

Check `wrapper_log.txt`. The `Starting:` line should show `EpicGamesLauncher.exe` and a `Z:\...` API path. If you share the log, remove `-epicusername` and `-epicuserid` first.

You must be logged into a Rockstar/Social Club account that is linked to your Epic account.

## Build

```
x86_64-w64-mingw32-gcc -O2 -o PlayGTAV.exe wrapper.c -luser32
x86_64-w64-mingw32-gcc -O2 -o EpicGamesLauncher.exe epic.c
```

## Status

Works for the author's setup (CachyOS, KDE, Epic Launcher Preview 0.139.0 AppImage, GE-Proton 11-14). Reports from other setups are welcome via Issues.
Important! GTA Online does not work! Rockstar games has not enabled BattleEye Linux support for GTA Online, thus BattleEye will not work. Anyone is welcome to help solve this somehow. The Story Mode of course still works.

## Disclaimer

Unofficial, not affiliated with Epic Games or Rockstar. It does not modify game files, bypass ownership or anti-cheat; it only fixes how the launcher is started. You need to own the game on Epic.

# SEE THE ORIGINAL REPO HERE
## https://github.com/lberatl/PlayRDR2-EpicPreview-Linux
