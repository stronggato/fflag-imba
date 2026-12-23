# Roblox Fast Flags — Imba Collection

<p align="center"><b>Curated client-side FastFlag presets for the Vexor Roblox build dump</b></p>

> [!WARNING]
> This is a research/community collection. FastFlags are client configuration knobs, not server permissions. A flag cannot reliably grant admin rights, Robux, ownership of another player's character, or server-side authority. Network and physics presets may desync, break games, or be detected by experience anti-cheat.

## What is included

Only flags that passed both checks are published:

1. The normalized name exists in the Vexor dump for `version-c1f9d027352b4852`.
2. The full typed name exists in the current Roblox Client Tracker variable list used during curation.

The dump contains names and addresses, not behavioral documentation. Descriptions are therefore labeled:

- **Documented** — behavior is directly described by a source or is obvious from the flag name.
- **Community reported** — behavior is reported in the community README but was not independently tested here.
- **Experimental** — likely to alter networking or physics; effect and safety are not guaranteed.

## Presets

### Visuals

- [Fullbright / reduced shadows](configs/visuals/fullbright.json) — attempts to reduce shadowing, pause voxelizer work, and remove grass. **Community reported / experimental.**
- [Mesh level of detail and frame target](configs/visuals/mesh-lod-and-fps.json) — forces low mesh level-of-detail thresholds and a high client frame target. **Community reported.**

### Interface

- [FPS counter and camera](configs/interface/fps-and-camera.json) — displays client FPS and increases the local camera zoom limit. **Documented by names; zoom depends on experience scripts.**
- [Debug visual overlays](configs/interface/debug-visuals.json) — draws broad-phase, bounding-volume and humanoid debug visuals. **Documented/debug-only.**

### Physics and networking

- [Network desync](configs/physics/network-desync.json) — changes the physics sender rate, server translation cutoff and missed-step history. **Experimental; can make the local and server views disagree.**
- [Client simulation radius](configs/physics/network-ownership.json) — requests very large client simulation-radius values. **Experimental; server authority may override it.**
- [Animation and rig experiments](configs/physics/animation-and-rig.json) — limits active animation tracks and changes humanoid adaptive stepping. **Community reported / experimental.**

### Performance

- [Low quality with distant rendering](configs/performance/low-quality-high-distance.json) — lowers FRM/grass/terrain settings while retaining selected distance behavior. **Community reported.**
- [FPS unlock](configs/performance/fps-unlock.json) — removes the legacy 240 FPS cap and requests an unlimited target. **Client-side only; actual FPS remains hardware/display dependent.**

### Client-side advantages lab

- [Client-side advantage experiments](configs/lab/client-side-advantages.json) — combines the network presets commonly described as invisibility/desync/network ownership. **Unverified for this build and may only affect local interpolation; no server privilege is implied.**

## Installation

1. Open Bloxstrap → **Fast Flags** → **Fast Flag Editor** → **Import JSON**.
2. Import one preset at a time.
3. Restart Roblox after changing flags.
4. Remove a preset if the client crashes, fails to join, or physics becomes unstable.

For a normal Roblox installation, put the chosen JSON in `ClientSettings/ClientAppSettings.json` under the active Roblox version directory.

## Build provenance

- Vexor Roblox build: `version-c1f9d027352b4852`
- Vexor dump time: `04:43 19/12/2026`
- Vexor reported: 15,540 offsets and 501 validated entries
- Full provenance: [`sources/`](sources/)

The Vexor offsets themselves are intentionally not included as usable memory addresses. They are build-specific implementation details and are not required for `ClientAppSettings.json`.

## Excluded

Removed from the collection: telemetry-only flags, crash flags, HTTP-budget abuse, flags with no useful client effect, missing current-build names, and claims of server/admin privilege that cannot be established from a client flag.

## Disclaimer

This repository is not affiliated with Roblox Corporation, Vexor, Bloxstrap, or the Roblox Client Tracker maintainers.
