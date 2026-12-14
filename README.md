<p align="center">
  <img src="icon.svg" width="96" height="96" alt="Lemmings 3D Icon">
</p>

<h1 align="center">Lemmings 3D</h1>

<p align="center">
  A standalone 3D diorama re-imagining of the classic puzzle-platformer — built with Three.js, procedural textures, and synthesized Web Audio.
</p>

<p align="center">
  <a href="https://hulkbuilder.github.io/lemmings-3d/"><strong>Play Live in Your Browser &rarr;</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Play-GitHub%20Pages-82e056?style=flat-square" alt="GitHub Pages">
  <img src="https://img.shields.io/badge/Three.js-0.180-7aa2f7?style=flat-square" alt="Three.js">
  <img src="https://img.shields.io/badge/Levels-10%20Dioramas-e0af68?style=flat-square" alt="10 Levels">
  <img src="https://img.shields.io/badge/License-MIT-a9b1d6?style=flat-square" alt="MIT License">
</p>

<p align="center">
  <img src="docs/preview.png" alt="Lemmings 3D Gameplay Preview" width="840">
</p>

---

## Highlights

- **10 Handcrafted Levels** across three classic difficulty tiers: **Fun** (1–4), **Tricky** (5–7), and **Taxing** (8–10)
- **All 8 Classic Skills** in authentic toolbar order: Climber, Floater, Bomber (`5..4..3..2..1` `"OH NO!"`), Blocker, Builder, Basher, Miner, and Digger
- **5 Themed 3D Biomes:** Lush Cavern, Marble Temple, Crystal Hollow, Molten Forge, and Citadel Sky-Keep
- **Destructible 3D Voxel Terrain:** Dig vertical shafts, mine diagonal tunnels, bash through stone walls, blast craters through bulkheads, and construct 12-step bridges
- **Tactile Modern Polish:** 3D skill preview ghosts, adjustable hatch Release Rate, 2× Fast-Forward, classic double-press Nuke, floating callouts, procedural Web Audio SFX, and automatic campaign save in `localStorage`
- **Zero Backend, Zero External Dependencies:** Runs 100% client-side in any modern desktop browser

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

---

## Controls

| Input | Action |
|---|---|
| `1` – `8` | Select skill: **1** Climb, **2** Float, **3** Bomb, **4** Block, **5** Build, **6** Bash, **7** Mine, **8** Dig |
| **Left Click** | Assign selected skill to hovered lemming |
| `← → ↑ ↓` / `WASD` + `Space` | Cycle targeting reticle between lemmings and assign skill |
| `[` / `]` | Decrease / increase hatch Release Rate |
| `F` | Toggle 2× Fast-Forward |
| `R` | Restart current level |
| `X` *(twice)* | Arm and trigger classic Nuke countdown |
| `Esc` / `P` | Pause / resume |
| `M` · `?` | Mute sound · Controls help |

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

## Repository Layout

```text
.
├── docs/              # Standalone web build served by GitHub Pages
│   ├── index.html     # Self-contained game (loads ./three.min.js)
│   ├── three.min.js   # Bundled Three.js 0.180 + bloom post-processing
│   ├── icon.svg       # Favicon & tile icon
│   └── preview.png    # Gameplay screenshot & Open Graph preview
├── index.html         # Game Vibes entry point (loads ../three.min.js)
├── icon.svg           # Game Vibes launcher icon
├── LICENSE            # MIT License
└── README.md
```

## License

Released under the [MIT License](LICENSE).
