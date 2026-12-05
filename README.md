# darkTetra05c — Draco Field

A no-dependency, local two-player canvas prototype. The Draco-derived radial playfield is a flat x/z projection of compact mesh-node centers; the original GLB is not required.

## Run locally

From this directory, start any static HTTP server, for example:

```powershell
python -m http.server 8000
```

Open `http://localhost:8000/`. If `index.html` is opened directly as a `file://` URL, browsers may block the JSON fetch; the game then switches to its deterministic procedural radial field.

## Controls and prototype rules

- Player 1 and Player 2 take turns locally on the same screen.
- Click a lit cell in the active player's cube to spawn and launch a seed. Seeds can only spawn in the active player's cube. The cube has a 3×3 footprint and Shramm tower layers Z0–Z_Shramm_Max (Z3 here).
- Each launch creates a seeded 26-segment trajectory using the 26 neighboring lattice directions. A segment-vs-AABB ray test checks the actual opposing cube volume.
- A hit scores one point; a miss scores nothing. Either result passes the turn. First player to three hits wins.
- **Rarefact veil** obscures the rendered field, paths, and cubes. It does not participate in or modify hit testing.
- Drag the main canvas to orbit around the active player's cube; scroll to zoom. **Focus my cube** and **Full field** are quick view controls. The separate overview always shows both cubes and the complete radial field.
- **Reset match** starts a fresh deterministic match. The seed derives from turn number and launch cell.

These are explicit prototype rules, not rules inferred from the source game. There is no backend, networking, or persistent match state.

## Draco field data

`assets/pathfield_asset_nodes.json` is the compact 29 KB public node-center sample sourced from `ZZF001a.draco.glb` in the Theoretics pathfield site. The app maps the long z axis across the radial arena and maps x to planar depth, then renders the sampled points and their nearby mesh edges. It does not download or render the 69 MB GLB. If the asset cannot be fetched or parsed, a deterministic radial point field is used instead.

The “EpDT reference area: 116” badge is a reference benchmark from the pathfield site, not a game score or collision parameter.
