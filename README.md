# darkTetra05c — Draco Field

A no-dependency, local two-player canvas prototype. The Draco-derived radial playfield is a flat x/z projection of compact mesh-node centers; the original GLB is not required.

## Run locally

From this directory, start any static HTTP server, for example:

```powershell
python -m http.server 8000
```

Open `http://localhost:8000/`. If `index.html` is opened directly as a `file://` URL, browsers may block the JSON fetch; the game then switches to its deterministic procedural radial field.

## Controls and prototype rules

- **Opponent** defaults to CPU. Choose **Local player** for pass-and-play on the same screen.
- Click a lit cell in the active player's cube to spawn and launch an orb. The cubes contain visible target orbs at their 3×3 cells on Shramm tower layers Z0–Z_Shramm_Max (Z3 here).
- Each launch creates a seeded 26-segment trajectory using the 26 neighboring lattice directions. Scoring uses swept sphere-to-sphere contacts between the projectile orb and distinct opponent target orbs; merely crossing a cube volume or striking field geometry scores nothing.
- Each distinct opposing orb hit awards one point, so one shot can score multiple points. An orb is counted at most once per shot even when multiple path segments overlap it. A miss scores nothing. Either result passes the turn; first to ten orb-hit points wins.
- **Rarefact veil** obscures the rendered field, paths, and cubes. It does not participate in or modify orb collision.
- Drag the main canvas to orbit around the active player's cube; scroll to zoom. **Focus my cube** and **Full field** are quick view controls. The separate overview always shows both cubes and the complete radial field.
- **Reset match** starts a fresh deterministic match. The seed derives from turn number and launch cell.

The CPU uses a seeded, legal cube cell and the same shot resolver as a human; it waits briefly between turns. These are explicit prototype rules, not rules inferred from the source game.

## sdphCache

The browser stores derived path data in `localStorage` under the exact key `sdphCache`. Version 2 keeps up to 128 deterministic shot records, indexed by turn/player/cell:

- `theta` contains 26 azimuth/elevation pairs (radians) for each trajectory.
- `graphTurnbasis` contains the 26-neighbor direction index for each path segment, the quantized path vertices, seed, launch cell, and the distinct target-orb IDs hit (which determine the score).

The cache survives reloads on the same origin; a repeated shot reuses its saved values. Version 2 adds target-orb impact IDs to the cached collision result; version 1 records are ignored and rebuilt. Match scores and whose turn it is are not persisted. A cache-status line reports counts and storage errors; if browser storage is unavailable, the current game remains playable with an in-memory cache.

This prototype has no multiplayer queue, backend, or online matchmaking. The CPU and local-player modes are the only opponents.

## Draco field data

`assets/pathfield_asset_nodes.json` is the compact 29 KB public node-center sample sourced from `ZZF001a.draco.glb` in the Theoretics pathfield site. The app maps the long z axis across the radial arena and maps x to planar depth, then renders the sampled points and their nearby mesh edges. It does not download or render the 69 MB GLB. If the asset cannot be fetched or parsed, a deterministic radial point field is used instead.

The “EpDT reference area: 116” badge is a reference benchmark from the pathfield site, not a game score or collision parameter.
