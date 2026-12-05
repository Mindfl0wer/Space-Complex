# Space Complex (NES / 6502 Engine Overhaul)

An extensive engine expansion, custom boss/enemy AI framework, pixel-art overhaul, and original chiptune soundtrack built in **6502 Assembly** (2016–present).

## Gameplay & Engine Highlights

| Custom Boss AI & Physics | Narrative Dialogue & Custom UI |
| :---: | :---: |
| ![Giant Kraid Prototype](docs/media/giant_kraid.gif) | ![Dialogue & Portrait System](docs/media/dialogue_scene.gif) |
| Multi-state boss AI, standable spike platforms, Ice-Beam projectile freezing & weapon-scaled damage tables. | Custom dialogue window engine with character portraits and dynamic VRAM updates. |

| Custom Biome Tilesets & Animations | Configurable Enemy AI Modifiers |
| :---: | :---: |
| ![Snow & Lava Biomes](docs/media/biomes.png) | ![Enemy Projectile System](docs/media/enemy_projectiles.gif) |
| Hand-crafted 8x8/16x16 tilesets (Snow Mountain, Basalt Lava, Parallax Woods) within strict NES palette limits. | Bitmask-driven per-slot behavior overrides (6 trajectory modes, RNG timers, custom sprite mapping). |

## Technical Architecture
* **Mapper Migration (MMC3 -> MMC5):** Expanded PRG/CHR addressing, atomic bank-switching, ExRAM utilization, and scanline raster effects.
* **Custom Screen Load Code (SLC) Scripting:** Modular per-room scripting interface controlling scrolling locks, parallax layers, water/low-gravity physics, vertical edge transitions, and boss triggers — documented in [`docs/SLC_Reference_v3.asm`](docs/SLC_Reference_v3.asm).
* **7-Channel Chiptune Soundtrack:** Original area themes and boss music composed in FamiTracker / FamiStudio (2A03 + MMC5 pulse channels) with custom fade-out and priority SFX mixing.
