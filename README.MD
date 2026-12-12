<p align="center">
  <img src="Useful Information/Arabian.png" width="800">
</p>

<h1 align="center">Arabian FPGA Core</h1>

<p align="center">
  Arcade hardware implementation for MiSTer FPGA
</p>

---

## Overview

FPGA implementation of **Arabian (1983)**, originally developed and released by Sun Electronics (Atari license in the US).

This core targets MiSTer FPGA and aims for accurate gameplay behavior, video timing, and sound reproduction.

---

## Core Information

| Field        | Value |
|--------------|--------|
| Core Name    | Arabian |
| Developer    | Sun Electronics |
| Players      | 1–2 alternating |

## Games

1 game, plus 1 other version in `_alternatives`:

| Game | Year | Genre | MAME set | Other versions (`_alternatives`) |
|------|------|-------|----------|----------------------------------|
| Arabian | 1983 | Maze | `arabian` | Arabian (Atari) |

---

## Controls

Default MiSTer gamepad mapping:

| Games | D-Pad / Joystick | A | Select | Start | Right Shoulder | Left Shoulder |
|-------|------------------|---|--------|-------|----------------|---------------|
| Arabian | Move (8-way) | Kick | Coin | Start 1P | Start 2P | Pause |

---

## Features

- Arcade-accurate CPU timing
- Sprite priority and layer handling
- High score saving support
- MAME artwork (bezel, backdrop, marquee): Game Options > Artwork, with the `_artwork` MRAs
- Flip Screen option: the whole picture turned 180° in the core (HDMI and analog)
- MiSTer-compatible .mra provided
- Verified ROM definitions with checksums

---

## ROM Requirements

ROM files are **not included**.

To use this arcade core, you must provide legally obtained ROM files.

To simplify setup:

- `.mra` files are provided in the **Releases** section.
- The `.mra` specifies all required ROM files along with checksums.
- The ROM `.zip` filename corresponds to the naming convention used by the MAME project.

For setup instructions and environment configuration, refer to:

MiSTer Arcade ROM guide:  
https://github.com/MiSTer-devel/Main_MiSTer/wiki/Arcade-Roms

---

## Installation

1. Copy the core `.rbf` file to your MiSTer `/_Arcade/cores` folder.
2. Copy the `.mra` files to your MiSTer `/_Arcade` folder, including the `_alternatives` folder (other versions of
   the games).
3. Place the appropriate ROM `.zip` files in your `/games/mame` directory.
4. Launch the core from the MiSTer Arcade menu.

**Artwork (optional):** use the MRAs from the `_artwork` folder instead, and put MAME's `arabian.zip` artwork file in
`/games/mame-artwork/`. The views are chosen under Game Options > Artwork.

---

## Legal Notice

This project contains **no copyrighted game data**.

Users are responsible for obtaining and using ROM files in accordance with applicable laws.

Do not request ROM files in issues or discussions.

---

## Credits

FPGA core development: RodimusFVC  
Original arcade game © Sun Electronics (Atari license)
