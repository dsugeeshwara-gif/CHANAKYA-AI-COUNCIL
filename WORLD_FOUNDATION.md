# CHANAKYA v1.5 — World Foundation

## Goal
Improve the existing Three.js world on the `v1.5-world-foundation` branch. Preserve the current playable prototype; do not rewrite the engine without evidence.

## Current baseline inspected
- Three.js ES modules loaded from jsDelivr using an import map.
- Perspective camera and OrbitControls.
- Procedural terrain, sea plane, shoreline cylinder, river tube, trees, huts, farms, rocks, clouds, and simple animated character rigs.
- Browser-side simulation state and localStorage save/load.
- Responsive canvas and touch input.

## Main limitations
1. The terrain is a square plane and the shoreline is a separate cylinder; the island silhouette and beach transition are not yet a coherent terrain system.
2. Ground texture and foliage placement use runtime randomness, so the world is not reproducible between reloads.
3. The river is a tube placed over the ground rather than a carved riverbed with banks and a continuous water surface.
4. Tree and building materials are procedural approximations, not high-detail authored photorealistic assets.
5. NPCs have simple limb swing and point-to-point movement; no navigation mesh, collision avoidance, or detailed task interactions yet.
6. Shadow and geometry costs need profiling on actual target phones before increasing detail.

## Implementation sequence

### WF-01 — Reproducible island terrain
- Replace the square-ground-plus-cylinder appearance with a seeded island heightfield and radial shoreline falloff.
- Create beach, grass, and rocky elevation zones from height and slope data.
- Keep the sea plane below the shoreline; avoid visible square edges.
- Acceptance: a continuous natural island silhouette from multiple camera angles, with no abrupt circular wall or square ground edge.

### WF-02 — River and water
- Generate a stable river path from a seeded curve.
- Add banks and a shallow riverbed; keep the water surface visually continuous.
- Acceptance: river joins the coast or terminates naturally, without a floating-tube appearance.

### WF-03 — Vegetation and rocks
- Use a deterministic seeded random generator for placement.
- Use instancing for repeated foliage and rocks where practical.
- Keep settlement clearings and paths free of obstructing trees.
- Acceptance: identical world layout after reload and fewer draw calls for repeated objects.

### WF-04 — Buildings and settlement layout
- Create modular building components with consistent scale, doors, windows, roofs, and foundations.
- Place buildings along paths and preserve walkable space.
- Acceptance: buildings sit on terrain without floating or sinking and remain legible on mobile.

### WF-05 — Mobile performance and quality tiers
- Add adaptive pixel ratio and shadow quality tiers.
- Handle WebGL context loss gracefully.
- Profile frame time, draw calls, and memory on a representative Android phone.
- Acceptance: document measured performance; do not claim a target frame rate until measured.

## Constraints
- Keep the existing Three.js dependency unless a measured limitation justifies change.
- No paid services or external AI API calls are required for this milestone.
- Never place API keys or secrets in client-side files.
- Keep `main` untouched; develop only on `v1.5-world-foundation`.
- Submit changes as a reviewable pull request. Do not merge or deploy without owner approval.

## Definition of done
Each work item must include changed-file list, before/after screenshots where useful, test steps, known limitations, and mobile performance observations.
