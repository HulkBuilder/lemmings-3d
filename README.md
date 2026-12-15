<p align="center">
  <img src="icon.svg" width="96" height="96" alt="Lemmings 3D Icon">
</p>

<h1 align="center">Lemmings 3D</h1>

<p align="center">
  A standalone 120 Hz 3D diorama re-imagining of the classic puzzle-platformer — built with Three.js, procedural textures, and synthesized Web Audio.
</p>

<p align="center">
  <a href="https://hulkbuilder.github.io/lemmings-3d/"><strong>Play Live in Your Browser &rarr;</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Play-GitHub%20Pages-82e056?style=flat-square" alt="GitHub Pages">
  <img src="https://img.shields.io/badge/Three.js-0.180-7aa2f7?style=flat-square" alt="Three.js">
  <img src="https://img.shields.io/badge/Levels-20%20Dioramas-e0af68?style=flat-square" alt="20 Levels">
  <img src="https://img.shields.io/badge/Physics-120%20Hz-ad8ee6?style=flat-square" alt="120 Hz Physics">
  <img src="https://img.shields.io/badge/License-MIT-a9b1d6?style=flat-square" alt="MIT License">
</p>

<p align="center">
  <img src="docs/preview.png" alt="Lemmings 3D Gameplay Preview" width="840">
</p>

---

## Highlights

- **20 Handcrafted Levels** across all four iconic tiers: **Fun** (1–4), **Tricky** (5–7), **Taxing** (8–15), and **Mayhem** (16–20)
- **All 8 Classic Skills** in authentic toolbar order: Climber, Floater, Bomber (`5..4..3..2..1` `"OH NO!"`), Blocker, Builder, Basher, Miner, and Digger
- **Interactive 3D Contraptions:** Coiled **Spring Bounce Pads** with smooth 120 Hz ballistic arcs, swirling **Arcane Teleporters**, **One-Way Directional Walls** (`>>>` / `<<<`), and **Twin Sky-Hatches**
- **9 Atmospheric 3D Biomes:** Lush Cavern, Marble Temple, Crystal Hollow, Molten Forge, Citadel Sky-Keep, Frozen Glacier (falling snow), Sunken Ruins (rising bubbles), Mayhem Inferno (rising embers), and Astral Sanctum
- **Arcade menu:** Preview each floating stage under a procedurally painted sky, choose a player name and chase a local top-10 spot on each level.
- **Rich Synthesized Web Audio:** Unique layered SFX per skill and gadget, victory fanfare, plus a toggleable retro baroque-chiptune background soundtrack (`B`)
- **Zero Backend, Zero Build Step:** Pure HTML5 + Three.js running client-side in any modern desktop browser with automatic `localStorage` campaign progress

---

## Campaign Levels

| # | Tier | Level | Biome |
|---:|:---:|---|---|
| 1 | **FUN** | Just Dig! | Lush Cavern |
| 2 | **FUN** | Only Floaters Survive | Lush Cavern |
| 3 | **FUN** | Tailor-Made for Blockers | Marble Temple |
| 4 | **FUN** | Now Use Miners | Crystal Hollow |
| 5 | **TRICKY** | Bridge the Chasm | Molten Forge |
| 6 | **TRICKY** | Bomber's Breakthrough | Molten Forge |
| 7 | **TRICKY** | Climb & Conquer | Marble Temple |
| 8 | **TAXING** | The Twin Shafts | Crystal Hollow |
| 9 | **TAXING** | One-Way Skyway | Citadel Sky-Keep |
| 10 | **TAXING** | The Grand Citadel | Citadel Sky-Keep |
| 11 | **TAXING** | Frostbyte Spring | Frozen Glacier |
| 12 | **TAXING** | The Portal Vault | Sunken Ruins |
| 13 | **TAXING** | One-Way Fortress | Marble Temple |
| 14 | **TAXING** | Twin Hatch Symphony | Crystal Hollow |
| 15 | **TAXING** | Pressure Chamber | Molten Forge |
| 16 | **MAYHEM** | Glacier Express | Frozen Glacier |
| 17 | **MAYHEM** | Abyssal Leap | Mayhem Inferno |
| 18 | **MAYHEM** | The Sunken Labyrinth | Sunken Ruins |
| 19 | **MAYHEM** | No Time to Waste | Mayhem Inferno |
| 20 | **MAYHEM** | Ascension of the Tribe | Astral Sanctum |

---

## Controls

On the title screen, click **Player** to edit your name (up to 12 characters). Press **Enter** to accept it, use **← / →** or **Levels** to pick a stage, then press **Space** to play. Pause to see the level hint or return to the main menu.

**Top scores** keeps each player's best clear per level: 100 points per rescue plus 5 per whole second remaining. Campaign points from earlier stages don't count toward that ranking. Names, scores and progress stay in the current browser profile; Game Vibes and the hosted site have separate saves. **New campaign** resets progress without erasing records.

| Input | Action |
|---|---|
| `1` – `8` | Select skill: **1** Climb, **2** Float, **3** Bomb, **4** Block, **5** Build, **6** Bash, **7** Mine, **8** Dig |
| **Left Click** | Assign selected skill to hovered lemming |
| `← → ↑ ↓` / `WASD` + `Space` | Cycle targeting reticle between lemmings and assign skill |
| `[` / `]` | Decrease / increase hatch Release Rate |
| `F` | Toggle 2× Fast-Forward |
| `R` | Restart current level |
| `B` | Toggle synthesized chiptune music |
| `X` *(twice)* | Arm and trigger classic Nuke countdown |
| `Esc` / `P` | Pause / resume |
| `M` · `?` | Mute all audio · Controls help |

---

## Run Locally

No build step or package manager required — serve the self-contained `docs/` directory with any static HTTP server:

```bash
git clone https://github.com/HulkBuilder/lemmings-3d.git
cd lemmings-3d
python3 -m http.server 8000 --directory docs
```

Then open **`http://localhost:8000/`** in your browser.

### Optional: Install in Omarchy Game Vibes

```bash
omarchy games vibes install https://github.com/HulkBuilder/lemmings-3d.git
```

---

## License

Released under the [MIT License](LICENSE).
