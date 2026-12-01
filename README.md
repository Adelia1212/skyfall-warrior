# Skyfall Warrior — Z-Axis Awards (Gaming track)

A God of War-style 3D action adventure built with Three.js. **A NEW game — not a sequel to LUMO.**

## How to run

Serve over HTTP (Chrome blocks ES modules from `file://`):

```bash
cd new-game
python3 -m http.server 8000
# open http://localhost:8000/ in Chrome
```

Or deploy the whole `new-game/` folder to GitHub Pages (static hosting, no build step).

## What is inside

| File | What it is |
|---|---|
| `index.html` | The whole game (HUD, shop, combat, audio, recorder) |
| `three.module.js` | Three.js r160 core, bundled locally (no CDN) |
| `GLTFLoader.js` / `BufferGeometryUtils.js` | Official three r160 loader + util, vendored locally |
| `assets/warrior.glb` (19.1 MB) | Player: heroic god-style warrior (Tripo) |
| `assets/human.glb` (20.6 MB) | Human-form monster (Tripo) |
| `assets/demon.glb` (15.2 MB) | Demon-form monster (Tripo) |
| `assets/dragon.glb` (12.8 MB) | Fire Dragon boss (Tripo) |
| `assets/island.glb` (14.4 MB) | Floating island with grass + crystal spire (Tripo Image-to-3D from Dell's Meshy island) |
| `assets/crystal.glb` (5.0 MB) | Crystal Shard collectible (Tripo Image-to-3D from Dell's Meshy Crystal Shard; 58,140 faces, 1.00 m tall) |
| `test-skyfall.js` | Headless logic test — `node test-skyfall.js` (87 checks) |

Crystals are the real Crystal Shard GLB (loaded once, cloned per crystal), with an emissive boost + glow sprite so the collectible stays clearly visible. A procedural octahedron is kept only as a fallback if the GLB fails to load.

## The game

- **Nickname first:** type your warrior name before playing. It shows in the HUD.
- **3 BIG floating islands** (Sunrise 80m, Ember 90m, Crown 100m scale): walk at normal speed, the islands are big, not the walking slow.
- **Goal:** collect all **15 crystals** (4 + 5 + 6), open **5 treasure chests** (walk over them), slay **13 monsters** and the **Fire Dragon boss** on Crown Isle. Collecting all crystals on an island opens its golden gate to the next island.
- **Combat:** Left click sword attack • **Q** Flame Dash • **E** Whirlwind • **F** Crystal Burst • **V** Skyfall ultimate (needs a full energy meter, charged by dealing damage).
- **Shop (B):** crystals buy weapons — Ember Blade (3💎, +50% attack), Storm Sword (5💎, +25% attack / +30% speed), Titan Axe (8💎, +100% attack). The **ETH / USDT / SOLANA exchange is shown but LOCKED** ("coming soon — in development" teaser, not a real exchange).
- **Controls:** WASD move • hold **Right Click + move mouse** to look (NO pointer lock — the cursor always stays visible so buttons stay clickable) • Space jump • M mute • **R** record gameplay • Esc pause. Touch devices get a joystick + buttons.
- **Recorder:** REC button or R records canvas + game audio to `skyfall-gameplay.webm`, auto-stops at 65s.
- **Sound:** cheerful looping melody (triangle-wave, C major pentatonic) + synthesized SFX. No low constant pad.

## Verify

```bash
node test-skyfall.js        # 84 checks, must all pass (run 3x, all passed)
```

`node --check` passes on the game script, the test, and both vendored loader files.

## Known limitations / QA notes for the visual playtest

1. **High-poly GLBs = heavy.** Warrior 501,942 faces, human 501,370, demon 344,162, dragon 245,618, island 298,046. The game clones each GLB once (geometry/material shared, no double loads) and has adaptive pixel ratio (drops from 1.5 → 1.0 if FPS < 26). On a strong PC it should run fine; on a weak PC (SwiftShader / old GPU) expect low FPS. Total assets ≈ 84 MB.
2. **Model facing is an assumption.** The Tripo GLBs are static single-mesh models with no forward marker; the code assumes they face +Z. If the warrior or a monster walks backwards in the playtest, flip its entry in `CFG.modelForward` (e.g. `warrior: Math.PI`) — one-line fix, marked in the code.
3. **Island walk surface:** the island GLB's grass plateau sits at 70% of the model height (measured from the vertex data); the player walks on a flat disc at that height. If the visual grass top looks higher/lower than the player's feet, adjust `CFG.islandTopY`.
4. **No live-browser visual test was possible in the build VM** (VM Chromium refuses to launch). The game MUST be play-tested in Dell's Chrome before reporting ready: check warrior visibility, facing, island scale, gate teleport, skills, shop, and recorder.
5. **GLB load failure fallback:** if any GLB fails to load, a procedural placeholder (colored capsule / cone island) is used and the game still runs.

## Copyright

© 2026 Adelia1212. All Rights Reserved. See LICENSE.
