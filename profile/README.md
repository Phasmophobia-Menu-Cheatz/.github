<h1>Phasmophobia Menu Cheatz — tabs, config and setup</h1>

[![Download Phasmophobia Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Entity, objective and chase layers — the information the game keeps in the dark.**

A menu for Phasmophobia: entity or killer tracking, objective progress, chase state and item locations, drawn as separate layers so the overlay does not spoil the entire match at once.

## Tab overview

| Tab | What it covers | Options |
|---|---|---|
| 🎯 Aim | FOV, smoothing, hitbox priority, visibility | 8 |
| 👁️ Vision | Boxes, skeletons, distance, loot markers | 8 |
| 🎯 Objectives & entities | menu specifics | 8 |
| 🎛️ Menu & profiles | Profiles, hotkeys, logs, panic key | 8 |

<details>
<summary><b>🎯 Aim</b> — 8 options</summary>

- Sensitivity multiplier independent of the in-game value
- Hitbox priority — head, chest, nearest visible part
- Per-weapon aim profiles switched with a hotkey
- Instant disable key that overrides every tab at once
- Aim trace readout showing the last engagement inside the menu
- Ignore downed or already-engaged targets toggle
- Aimbot tab with an adjustable FOV radius in pixels
- Per-profile smoothing so a sniper and a rifle never share a curve

</details>

<details>
<summary><b>👁️ Vision</b> — 8 options</summary>

- Preset cycling hotkey for different engagement ranges
- Name labels with team and enemy colour separation
- Off-screen direction arrows for threats behind you
- Snaplines drawn from screen centre
- Minimal mode — two colours, boxes only, one hotkey
- Streamproof rendering so the overlay stays out of captures
- Skeleton rendering with joint points
- Grenade and utility markers with a fuse readout

</details>

<details>
<summary><b>🎯 Objectives & entities</b> — 8 options</summary>

- Chase direction indicator
- Item and chest locations
- Exit and escape route markers
- Timer for the current phase
- Perk and perk-slot indicators
- Objective and generator progress bars
- Entity or killer state readout
- Minimal mode — progress only, no positions

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Multi-profile slots for different playstyles
- Automatic config backup before every update
- Hotkey editor with conflict detection
- Menu scale, opacity and theme controls
- Portable folder layout — move it, back it up, delete it
- Clean exit with no background process left behind
- Log rotation so long sessions stay readable
- Tabs with a search box across every module

</details>

## How it works

Horror is a game of incomplete information by design. The menu is most useful when it exposes progress and direction rather than exact positions — knowing an objective is forty percent done and roughly where the chase is heading beats a wallhack that removes the tension outright.

The menu is a separate process. It reads what it needs, draws over the game window, and writes only to `config/` and `logs/` inside its own folder. Nothing is injected into Phasmophobia and no game file is replaced — which is why removal is a directory delete.

## Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Phasmophobia and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

**After the first launch:** open the config, set the tabs you actually use, save a profile. Every session after that restores the same layout instead of asking again.

## Files on disk

```text
phasmophobia-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 8 GB | 16 GB |
      | GPU | Any DirectX 11 capable | Any dedicated GPU |

## Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add to exclusions |
| Overlay invisible | Start the menu first, then the game |
| Aim overshoots | Raise smoothing, lower FOV, add deadzone |
| Frames drop | Lower vision range, turn off skeletons |
| Nothing after a patch | Check for a refreshed build |

## Keywords

phasmophobia menu cheatz, phasmophobia menu cheats, phasmophobia cheat menu, phasmophobia mod menu, phasmophobia menu, phasmophobia cheats, phasmophobia hacks, phasmophobia cheat panel, phasmophobia cheat download, phasmophobia menu download 2026, phasmophobia cheats 2026, phasmophobia esp, phasmophobia esp download, phasmophobia aura esp, phasmophobia aura esp download, phasmophobia wallhack

phasmophobia wallhack download, phasmophobia objective esp, phasmophobia objective esp download, phasmophobia timer overlay, phasmophobia timer overlay download, phasmophobia speed hack, phasmophobia speed hack download, phasmophobia trainer, phasmophobia trainer download, phasmophobia mod menu download, phasmophobia cheat panel download, phasmophobia external menu, phasmophobia external menu download, phasmophobia entity tracker, phasmophobia entity tracker download, phasmophobia item esp

phasmophobia item esp download, phasmophobia cheat features, phasmophobia menu tabs, phasmophobia cheat overlay, phasmophobia external overlay, phasmophobia cheat config, phasmophobia cheat profile, phasmophobia menu settings, phasmophobia cheat guide, phasmophobia cheat setup, phasmophobia cheat tutorial, phasmophobia cheat not working, phasmophobia cheat update, phasmophobia cheat reddit, phasmophobia cheat github, phasmophobia cheat working

phasmophobia menu cheatz download, phasmophobia best cheats, phasmophobia cheat pc, phasmophobia cheat windows 10, phasmophobia cheat windows 11, phasmophobia cheat system requirements

[![Download Phasmophobia Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)
