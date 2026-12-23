# Verification and confidence

## What was actually verified

- Every published key exists in the Vexor dump normalized-name set for `version-c1f9d027352b4852`.
- Every published full typed key exists in the current `FVariables.txt` snapshot.
- Every generated JSON file parses successfully.
- The repository contains 260 individual catalog entries and 260 README entry headings.

## Confidence levels

| Level | Meaning | Count |
| --- | --- | ---: |
| Community-reported | The old community README describes this exact flag and effect; it was not run in-game here. | 4 |
| Name-derived | The flag name and category suggest the description; runtime behavior is unverified. | 256 |

## Community-reported mappings

### `FFlagDebugHumanoidRendering`

- **Effect:** Enables humanoid rendering diagnostics and adornments.
- **Value in catalog:** `True`
- **Source mapping:** Dthesle/RBXFFLAGS README: Humanoid rendering UI
- **Runtime status:** not verified on the Vexor build.

### `FFlagDebugDisplayFPS`

- **Effect:** Enables the client FPS display.
- **Value in catalog:** `True`
- **Source mapping:** Dthesle/RBXFFLAGS README: Display FPS
- **Runtime status:** not verified on the Vexor build.

### `DFFlagDebugDrawBvhNodes`

- **Effect:** Draws broad-volume hierarchy nodes used by collision queries.
- **Value in catalog:** `True`
- **Source mapping:** Dthesle/RBXFFLAGS README: Humanoid Outline (complex)
- **Runtime status:** not verified on the Vexor build.

### `DFFlagDebugDrawBroadPhaseAABBs`

- **Effect:** Draws broad-phase physics bounding boxes for debugging.
- **Value in catalog:** `True`
- **Source mapping:** Dthesle/RBXFFLAGS README: Humanoid Outline
- **Runtime status:** not verified on the Vexor build.

## Important limitation

The Vexor JSON is an address/name dump. It does not contain flag values or semantic documentation. A name match is not proof that a client override will be honored, and a community report from an older Roblox build is not proof of current behavior.
