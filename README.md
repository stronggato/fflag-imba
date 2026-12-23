# Roblox Fast Flags — Imba Collection

> [!WARNING]
> This is a curated research list. The Vexor dump provides names and addresses, not semantic documentation. Every entry below has an explicit confidence label. Client flags cannot reliably grant server/admin privileges.

**Build:** `version-c1f9d027352b4852`  
**Individual flags:** **260**  
**Vexor source entries:** 15,537 parsed from the published JSON  

## How to use

Import one JSON block into Bloxstrap Fast Flag Editor, or use a category bundle from [`configs/`](configs/). Restart Roblox after changes. Test one flag at a time when using experimental physics/network entries.

## List meanings

- `✨ Community reported` — behavior is reported by the community source but not tested here on this build.
- `⚠️ Name-derived; runtime unverified` — description is based on the flag name and engine naming; actual behavior is not confirmed.
- `Client-side` — applies to the local client unless the server separately accepts or overrides it.

## Navigation

- [Visuals](#visuals)
- [Physics](#physics)
- [Interface](#interface)
- [Performance](#performance)
- [Debug](#debug)

## Visuals

Visual rendering, lighting, terrain, mesh and texture controls.

### Enable clo d

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable clo d. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEnableCLoD`  
**Value:** `True`

```json
{
  "DFFlagEnableCLoD": "True"
}
```

### Move prerender

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to move prerender. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagMovePrerender`  
**Value:** `True`

```json
{
  "FFlagMovePrerender": "True"
}
```

### Move prerender v2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to move prerender v2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagMovePrerenderV2`  
**Value:** `True`

```json
{
  "FFlagMovePrerenderV2": "True"
}
```

### Debug texture pack

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug texture pack. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugTexturePack`  
**Value:** `True`

```json
{
  "FFlagDebugTexturePack": "True"
}
```

### Terrain water flow

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to terrain water flow. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTerrainWaterFlow`  
**Value:** `True`

```json
{
  "FFlagTerrainWaterFlow": "True"
}
```

### Render material occ

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render material occ. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderMaterialOcc`  
**Value:** `True`

```json
{
  "FFlagRenderMaterialOcc": "True"
}
```

### Slow down rendering

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to slow down rendering. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagSlowDownRendering`  
**Value:** `True`

```json
{
  "FFlagSlowDownRendering": "True"
}
```

### Texture pack occ map

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to texture pack occ map. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTexturePackOccMap`  
**Value:** `True`

```json
{
  "FFlagTexturePackOccMap": "True"
}
```

### Debug load render doc

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug load render doc. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugLoadRenderDoc`  
**Value:** `True`

```json
{
  "FFlagDebugLoadRenderDoc": "True"
}
```

### Render stars as quads

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render stars as quads. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderStarsAsQuads`  
**Value:** `True`

```json
{
  "FFlagRenderStarsAsQuads": "True"
}
```

### Debug draw lo dextents

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug draw lo dextents. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugDrawLoDExtents`  
**Value:** `True`

```json
{
  "FFlagDebugDrawLoDExtents": "True"
}
```

### Flat mid phase terrain

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to flat mid phase terrain. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagFlatMidPhaseTerrain`  
**Value:** `True`

```json
{
  "FFlagFlatMidPhaseTerrain": "True"
}
```

### Render enable multi ve

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render enable multi ve. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderEnableMultiVE`  
**Value:** `True`

```json
{
  "FFlagRenderEnableMultiVE": "True"
}
```

### Render hbao normal bias

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render hbao normal bias. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderHbaoNormalBias`  
**Value:** `True`

```json
{
  "FFlagRenderHbaoNormalBias": "True"
}
```

### Render water demote shq

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render water demote shq. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderWaterDemoteSHQ`  
**Value:** `True`

```json
{
  "FFlagRenderWaterDemoteSHQ": "True"
}
```

### Shadow fvalues enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to shadow fvalues enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagShadowFValuesEnabled`  
**Value:** `True`

```json
{
  "FFlagShadowFValuesEnabled": "True"
}
```

### Enable mesh preloading

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable mesh preloading. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEnableMeshPreloading`  
**Value:** `True`

```json
{
  "DFFlagEnableMeshPreloading": "True"
}
```

### Enable bake to mesh async

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable bake to mesh async. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableBakeToMeshAsync`  
**Value:** `True`

```json
{
  "FFlagEnableBakeToMeshAsync": "True"
}
```

### Render api979 property3

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render api979 property3. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderAPI979Property3`  
**Value:** `True`

```json
{
  "FFlagRenderAPI979Property3": "True"
}
```

### Render api979 streaming

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render api979 streaming. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderAPI979Streaming`  
**Value:** `True`

```json
{
  "FFlagRenderAPI979Streaming": "True"
}
```

### Terrain virtual texture

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to terrain virtual texture. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTerrainVirtualTexture`  
**Value:** `True`

```json
{
  "FFlagTerrainVirtualTexture": "True"
}
```

### Enable mesh preloading2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable mesh preloading2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEnableMeshPreloading2`  
**Value:** `True`

```json
{
  "DFFlagEnableMeshPreloading2": "True"
}
```

### Tm2 mark shadow textures

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to tm2 mark shadow textures. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagTM2MarkShadowTextures`  
**Value:** `True`

```json
{
  "DFFlagTM2MarkShadowTextures": "True"
}
```

### Enable segment mesh async

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable segment mesh async. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableSegmentMeshAsync`  
**Value:** `True`

```json
{
  "FFlagEnableSegmentMeshAsync": "True"
}
```

### Render pipeline skinning

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render pipeline skinning. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderPipelineSkinning`  
**Value:** `True`

```json
{
  "FFlagRenderPipelineSkinning": "True"
}
```

### Render time scale enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render time scale enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderTimeScaleEnabled`  
**Value:** `True`

```json
{
  "FFlagRenderTimeScaleEnabled": "True"
}
```

### Fix texture preload index

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to fix texture preload index. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagFixTexturePreloadIndex`  
**Value:** `True`

```json
{
  "DFFlagFixTexturePreloadIndex": "True"
}
```

### Enable material generator

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable material generator. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableMaterialGenerator`  
**Value:** `True`

```json
{
  "FFlagEnableMaterialGenerator": "True"
}
```

### Enable texture generator2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable texture generator2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableTextureGenerator2`  
**Value:** `True`

```json
{
  "FFlagEnableTextureGenerator2": "True"
}
```

### Fix mesh part head textures

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to fix mesh part head textures. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagFixMeshPartHeadTextures`  
**Value:** `True`

```json
{
  "FFlagFixMeshPartHeadTextures": "True"
}
```

### Terrain editor generation

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to terrain editor generation. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTerrainEditorGeneration`  
**Value:** `True`

```json
{
  "FFlagTerrainEditorGeneration": "True"
}
```

### Terrain submesh occlusion

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to terrain submesh occlusion. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTerrainSubmeshOcclusion`  
**Value:** `True`

```json
{
  "FFlagTerrainSubmeshOcclusion": "True"
}
```

### Terrain vt bypass feedback

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to terrain vt bypass feedback. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTerrainVtBypassFeedback`  
**Value:** `True`

```json
{
  "FFlagTerrainVtBypassFeedback": "True"
}
```

### Texture pack uvtransform2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to texture pack uvtransform2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTexturePackUVTransform2`  
**Value:** `True`

```json
{
  "FFlagTexturePackUVTransform2": "True"
}
```

### Debug draw occlusion paths

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug draw occlusion paths. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugDrawOcclusionPaths`  
**Value:** `True`

```json
{
  "DFFlagDebugDrawOcclusionPaths": "True"
}
```

### Debug render letter boxing

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug render letter boxing. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugRenderLetterBoxing`  
**Value:** `True`

```json
{
  "DFFlagDebugRenderLetterBoxing": "True"
}
```

### Enable texture preloading

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable texture preloading. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEnableTexturePreloading`  
**Value:** `True`

```json
{
  "DFFlagEnableTexturePreloading": "True"
}
```

### Dmctcapture terrain deltas

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to dmctcapture terrain deltas. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDMCTCaptureTerrainDeltas`  
**Value:** `True`

```json
{
  "FFlagDMCTCaptureTerrainDeltas": "True"
}
```

### Debug render terrain shadow

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug render terrain shadow. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugRenderTerrainShadow`  
**Value:** `True`

```json
{
  "FFlagDebugRenderTerrainShadow": "True"
}
```

### Debug sashow texture pack id

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sashow texture pack id. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugSAShowTexturePackId`  
**Value:** `True`

```json
{
  "FFlagDebugSAShowTexturePackId": "True"
}
```

### Force off shadow for quest vr

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to force off shadow for quest vr. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagForceOffShadowForQuestVR`  
**Value:** `True`

```json
{
  "FFlagForceOffShadowForQuestVR": "True"
}
```

### Render color correction lut

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render color correction lut. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderColorCorrectionLUT`  
**Value:** `True`

```json
{
  "FFlagRenderColorCorrectionLUT": "True"
}
```

### Render performance overlay

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render performance overlay. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderPerformanceOverlay`  
**Value:** `True`

```json
{
  "FFlagRenderPerformanceOverlay": "True"
}
```

### Render queue sort by nearest

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render queue sort by nearest. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderQueueSortByNearest`  
**Value:** `True`

```json
{
  "FFlagRenderQueueSortByNearest": "True"
}
```

### Terrain chunk geometry pool

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to terrain chunk geometry pool. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTerrainChunkGeometryPool`  
**Value:** `True`

```json
{
  "FFlagTerrainChunkGeometryPool": "True"
}
```

### Create texture async enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to create texture async enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagCreateTextureAsyncEnabled`  
**Value:** `True`

```json
{
  "FFlagCreateTextureAsyncEnabled": "True"
}
```

### Debug check render threading

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug check render threading. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugCheckRenderThreading`  
**Value:** `True`

```json
{
  "FFlagDebugCheckRenderThreading": "True"
}
```

### Debug terrain dont flip quads

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug terrain dont flip quads. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugTerrainDontFlipQuads`  
**Value:** `True`

```json
{
  "FFlagDebugTerrainDontFlipQuads": "True"
}
```

### Debug terrain force hqshader

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug terrain force hqshader. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugTerrainForceHQShader`  
**Value:** `True`

```json
{
  "FFlagDebugTerrainForceHQShader": "True"
}
```

### Defer render selection reset

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to defer render selection reset. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDeferRenderSelectionReset`  
**Value:** `True`

```json
{
  "FFlagDeferRenderSelectionReset": "True"
}
```

### Enable navmesh thread yield3

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable navmesh thread yield3. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableNavmeshThreadYield3`  
**Value:** `True`

```json
{
  "FFlagEnableNavmeshThreadYield3": "True"
}
```

### Fix slow down rendering timer

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to fix slow down rendering timer. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagFixSlowDownRenderingTimer`  
**Value:** `True`

```json
{
  "FFlagFixSlowDownRenderingTimer": "True"
}
```

### Offscreen rendering enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to offscreen rendering enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagOffscreenRenderingEnabled`  
**Value:** `True`

```json
{
  "FFlagOffscreenRenderingEnabled": "True"
}
```

### Render light index texture2 d

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render light index texture2 d. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderLightIndexTexture2D`  
**Value:** `True`

```json
{
  "FFlagRenderLightIndexTexture2D": "True"
}
```

### Render particle warp texture

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render particle warp texture. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderParticleWarpTexture`  
**Value:** `True`

```json
{
  "FFlagRenderParticleWarpTexture": "True"
}
```

### Texture pack propset version

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to texture pack propset version. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTexturePackPropsetVersion`  
**Value:** `True`

```json
{
  "FFlagTexturePackPropsetVersion": "True"
}
```

### Video display fix rect render

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to video display fix rect render. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagVideoDisplayFixRectRender`  
**Value:** `True`

```json
{
  "FFlagVideoDisplayFixRectRender": "True"
}
```

### Render constant fog at low ql3

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render constant fog at low ql3. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagRenderConstantFogAtLowQL3`  
**Value:** `True`

```json
{
  "DFFlagRenderConstantFogAtLowQL3": "True"
}
```

### Slim enable shadow upload cap

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to slim enable shadow upload cap. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagSlimEnableShadowUploadCap`  
**Value:** `True`

```json
{
  "DFFlagSlimEnableShadowUploadCap": "True"
}
```

### Slim rendering upd cframe opt

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to slim rendering upd cframe opt. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagSlimRenderingUpdCFrameOpt`  
**Value:** `True`

```json
{
  "DFFlagSlimRenderingUpdCFrameOpt": "True"
}
```

### Video2 force render strategy

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to video2 force render strategy. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagVideo2ForceRenderStrategy`  
**Value:** `True`

```json
{
  "DFFlagVideo2ForceRenderStrategy": "True"
}
```

### Debug lightgrid cpuforce sync

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug lightgrid cpuforce sync. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugLightgridCPUForceSync`  
**Value:** `True`

```json
{
  "FFlagDebugLightgridCPUForceSync": "True"
}
```

### Debug rendering skip settling

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug rendering skip settling. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugRenderingSkipSettling`  
**Value:** `True`

```json
{
  "FFlagDebugRenderingSkipSettling": "True"
}
```

### Enable export mesh to glb async

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable export mesh to glb async. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableExportMeshToGlbAsync`  
**Value:** `True`

```json
{
  "FFlagEnableExportMeshToGlbAsync": "True"
}
```

### Preload texture items option4

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to preload texture items option4. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagPreloadTextureItemsOption4`  
**Value:** `True`

```json
{
  "FFlagPreloadTextureItemsOption4": "True"
}
```

## Physics

### Sim dcd enable lar6

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim dcd enable lar6. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagSimDcdEnableLAR6`  
**Value:** `True`

```json
{
  "FFlagSimDcdEnableLAR6": "True"
}
```

### Enable navigation v2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable navigation v2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableNavigationV2`  
**Value:** `True`

```json
{
  "FFlagEnableNavigationV2": "True"
}
```

### Debug sim primal exact c

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim primal exact c. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimPrimalExactC`  
**Value:** `True`

```json
{
  "DFFlagDebugSimPrimalExactC": "True"
}
```

### Debug sim raycast stats

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim raycast stats. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimRaycastStats`  
**Value:** `True`

```json
{
  "DFFlagDebugSimRaycastStats": "True"
}
```

### Debug humanoid rendering

> **Community reported** · **Client-side**
>
> Enables humanoid rendering diagnostics and adornments.

**Flag:** `FFlagDebugHumanoidRendering`  
**Value:** `True`

```json
{
  "FFlagDebugHumanoidRendering": "True"
}
```

### Physics new spanning tree

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to physics new spanning tree. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagPhysicsNewSpanningTree`  
**Value:** `True`

```json
{
  "FFlagPhysicsNewSpanningTree": "True"
}
```

### Debug sim shapecast stats

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim shapecast stats. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimShapecastStats`  
**Value:** `True`

```json
{
  "DFFlagDebugSimShapecastStats": "True"
}
```

### Render particles async sim

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to render particles async sim. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRenderParticlesAsyncSim`  
**Value:** `True`

```json
{
  "FFlagRenderParticlesAsyncSim": "True"
}
```

### Rbx transport physics clock

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to rbx transport physics clock. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRbxTransportPhysicsClock`  
**Value:** `True`

```json
{
  "FFlagRbxTransportPhysicsClock": "True"
}
```

### Aurora limit60 hz render sim

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to aurora limit60 hz render sim. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagAuroraLimit60HzRenderSim`  
**Value:** `True`

```json
{
  "DFFlagAuroraLimit60HzRenderSim": "True"
}
```

### Humanoid profiling enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to humanoid profiling enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagHumanoidProfilingEnabled`  
**Value:** `True`

```json
{
  "DFFlagHumanoidProfilingEnabled": "True"
}
```

### Sim adaptive enable eight dt

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim adaptive enable eight dt. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagSimAdaptiveEnableEightDt`  
**Value:** `True`

```json
{
  "DFFlagSimAdaptiveEnableEightDt": "True"
}
```

### Debug voxelizer disable simd

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug voxelizer disable simd. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugVoxelizerDisableSIMD`  
**Value:** `True`

```json
{
  "DFFlagDebugVoxelizerDisableSIMD": "True"
}
```

### Sim csg enable split apart api

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim csg enable split apart api. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagSimCsgEnableSplitApartApi`  
**Value:** `True`

```json
{
  "DFFlagSimCsgEnableSplitApartApi": "True"
}
```

### Sim reject disabled tool weld

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim reject disabled tool weld. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagSimRejectDisabledToolWeld`  
**Value:** `True`

```json
{
  "DFFlagSimRejectDisabledToolWeld": "True"
}
```

### Isrpeer scoped physics synch2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to isrpeer scoped physics synch2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagISRPeerScopedPhysicsSynch2`  
**Value:** `True`

```json
{
  "FFlagISRPeerScopedPhysicsSynch2": "True"
}
```

### Sim adaptive disable debounce

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim adaptive disable debounce. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagSimAdaptiveDisableDebounce`  
**Value:** `True`

```json
{
  "FFlagSimAdaptiveDisableDebounce": "True"
}
```

### Tag rule physics scope enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to tag rule physics scope enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTagRulePhysicsScopeEnabled`  
**Value:** `True`

```json
{
  "FFlagTagRulePhysicsScopeEnabled": "True"
}
```

### Debug sim solver align2 axes gs

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim solver align2 axes gs. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimSolverAlign2AxesGS`  
**Value:** `True`

```json
{
  "DFFlagDebugSimSolverAlign2AxesGS": "True"
}
```

### Sim adaptive enable60 hz parts

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim adaptive enable60 hz parts. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagSimAdaptiveEnable60HzParts`  
**Value:** `True`

```json
{
  "DFFlagSimAdaptiveEnable60HzParts": "True"
}
```

### Sim csgrefactor physics data3

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim csgrefactor physics data3. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagSimCSGRefactorPhysicsData3`  
**Value:** `True`

```json
{
  "DFFlagSimCSGRefactorPhysicsData3": "True"
}
```

### Use physics for emote auto turn

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to use physics for emote auto turn. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagUsePhysicsForEmoteAutoTurn`  
**Value:** `True`

```json
{
  "DFFlagUsePhysicsForEmoteAutoTurn": "True"
}
```

### Enable ads raycast face support

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable ads raycast face support. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableAdsRaycastFaceSupport`  
**Value:** `True`

```json
{
  "FFlagEnableAdsRaycastFaceSupport": "True"
}
```

### Debug draw collision summaries

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug draw collision summaries. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugDrawCollisionSummaries`  
**Value:** `True`

```json
{
  "DFFlagDebugDrawCollisionSummaries": "True"
}
```

### Debug sim disable warm starting

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim disable warm starting. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimDisableWarmStarting`  
**Value:** `True`

```json
{
  "DFFlagDebugSimDisableWarmStarting": "True"
}
```

### Debug sim levitation normal pd2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim levitation normal pd2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimLevitationNormalPD2`  
**Value:** `True`

```json
{
  "DFFlagDebugSimLevitationNormalPD2": "True"
}
```

### Debug sim primal profile labels

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim primal profile labels. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimPrimalProfileLabels`  
**Value:** `True`

```json
{
  "DFFlagDebugSimPrimalProfileLabels": "True"
}
```

### Humanoid replicate simulated2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to humanoid replicate simulated2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagHumanoidReplicateSimulated2`  
**Value:** `True`

```json
{
  "DFFlagHumanoidReplicateSimulated2": "True"
}
```

### Humanoid scale tight write gate

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to humanoid scale tight write gate. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagHumanoidScaleTightWriteGate`  
**Value:** `True`

```json
{
  "DFFlagHumanoidScaleTightWriteGate": "True"
}
```

### Voxelizer disable terrain simd

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to voxelizer disable terrain simd. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagVoxelizerDisableTerrainSIMD`  
**Value:** `True`

```json
{
  "DFFlagVoxelizerDisableTerrainSIMD": "True"
}
```

### Debug do not load humanoid sounds

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug do not load humanoid sounds. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugDoNotLoadHumanoidSounds`  
**Value:** `True`

```json
{
  "FFlagDebugDoNotLoadHumanoidSounds": "True"
}
```

### Sim solver water contact forces2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim solver water contact forces2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagSimSolverWaterContactForces2`  
**Value:** `True`

```json
{
  "FFlagSimSolverWaterContactForces2": "True"
}
```

### Simplify camera try zoom extents

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to simplify camera try zoom extents. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagSimplifyCameraTryZoomExtents`  
**Value:** `True`

```json
{
  "FFlagSimplifyCameraTryZoomExtents": "True"
}
```

### Fix transparent humanoid overlay

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to fix transparent humanoid overlay. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagFixTransparentHumanoidOverlay`  
**Value:** `True`

```json
{
  "FFlagFixTransparentHumanoidOverlay": "True"
}
```

### Debug sim move events to fixed step

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim move events to fixed step. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimMoveEventsToFixedStep`  
**Value:** `True`

```json
{
  "DFFlagDebugSimMoveEventsToFixedStep": "True"
}
```

### Debug sim primal force240 hz parts

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim primal force240 hz parts. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimPrimalForce240HzParts`  
**Value:** `True`

```json
{
  "DFFlagDebugSimPrimalForce240HzParts": "True"
}
```

### Aurora ignore non root part physics

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to aurora ignore non root part physics. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagAuroraIgnoreNonRootPartPhysics`  
**Value:** `True`

```json
{
  "FFlagAuroraIgnoreNonRootPartPhysics": "True"
}
```

### Debug humanoid new physics enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug humanoid new physics enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugHumanoidNewPhysicsEnabled`  
**Value:** `True`

```json
{
  "FFlagDebugHumanoidNewPhysicsEnabled": "True"
}
```

### Sim csglarge asset enable fallback

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim csglarge asset enable fallback. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagSimCSGLargeAssetEnableFallback`  
**Value:** `True`

```json
{
  "FFlagSimCSGLargeAssetEnableFallback": "True"
}
```

### Sim enable physics activity sensor

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim enable physics activity sensor. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagSimEnablePhysicsActivitySensor`  
**Value:** `True`

```json
{
  "FFlagSimEnablePhysicsActivitySensor": "True"
}
```

### Humanoid skip mesh part joint offset

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to humanoid skip mesh part joint offset. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagHumanoidSkipMeshPartJointOffset`  
**Value:** `True`

```json
{
  "FFlagHumanoidSkipMeshPartJointOffset": "True"
}
```

### Pclrefactor fix r6 missing humanoid

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to pclrefactor fix r6 missing humanoid. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagPCLRefactorFixR6MissingHumanoid`  
**Value:** `True`

```json
{
  "FFlagPCLRefactorFixR6MissingHumanoid": "True"
}
```

### Debug sim primal full position error

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim primal full position error. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimPrimalFullPositionError`  
**Value:** `True`

```json
{
  "DFFlagDebugSimPrimalFullPositionError": "True"
}
```

### Debug simulate exception at startup

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug simulate exception at startup. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimulateExceptionAtStartup`  
**Value:** `True`

```json
{
  "DFFlagDebugSimulateExceptionAtStartup": "True"
}
```

### Debug terrain simplified sdfmesher

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug terrain simplified sdfmesher. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugTerrainSimplifiedSDFMesher`  
**Value:** `True`

```json
{
  "DFFlagDebugTerrainSimplifiedSDFMesher": "True"
}
```

### Early return for physics properties

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to early return for physics properties. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEarlyReturnForPhysicsProperties`  
**Value:** `True`

```json
{
  "DFFlagEarlyReturnForPhysicsProperties": "True"
}
```

### Humanoid rig description debug draw

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to humanoid rig description debug draw. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagHumanoidRigDescriptionDebugDraw`  
**Value:** `True`

```json
{
  "DFFlagHumanoidRigDescriptionDebugDraw": "True"
}
```

### Sim editable mesh disable rendering

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim editable mesh disable rendering. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagSimEditableMeshDisableRendering`  
**Value:** `True`

```json
{
  "DFFlagSimEditableMeshDisableRendering": "True"
}
```

### Weld rigid enable skinning property

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to weld rigid enable skinning property. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagWeldRigidEnableSkinningProperty`  
**Value:** `True`

```json
{
  "DFFlagWeldRigidEnableSkinningProperty": "True"
}
```

### Use fixed simulation default enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to use fixed simulation default enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagUseFixedSimulationDefaultEnabled`  
**Value:** `True`

```json
{
  "FFlagUseFixedSimulationDefaultEnabled": "True"
}
```

### Debug sim ldlprogram print exec stats

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim ldlprogram print exec stats. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimLDLProgramPrintExecStats`  
**Value:** `True`

```json
{
  "DFFlagDebugSimLDLProgramPrintExecStats": "True"
}
```

### Debug sim primal convergence logging

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim primal convergence logging. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimPrimalConvergenceLogging`  
**Value:** `True`

```json
{
  "DFFlagDebugSimPrimalConvergenceLogging": "True"
}
```

### Debug simulate exception at shutdown

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug simulate exception at shutdown. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimulateExceptionAtShutdown`  
**Value:** `True`

```json
{
  "DFFlagDebugSimulateExceptionAtShutdown": "True"
}
```

### Partially compress physics packets2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to partially compress physics packets2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagPartiallyCompressPhysicsPackets2`  
**Value:** `True`

```json
{
  "DFFlagPartiallyCompressPhysicsPackets2": "True"
}
```

### Sim editable image disable rendering

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to sim editable image disable rendering. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagSimEditableImageDisableRendering`  
**Value:** `True`

```json
{
  "DFFlagSimEditableImageDisableRendering": "True"
}
```

### Debug sim force adaptive time stepping

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim force adaptive time stepping. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugSimForceAdaptiveTimeStepping`  
**Value:** `True`

```json
{
  "FFlagDebugSimForceAdaptiveTimeStepping": "True"
}
```

### Fix humanoid name occlusion cache time

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to fix humanoid name occlusion cache time. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagFixHumanoidNameOcclusionCacheTime`  
**Value:** `True`

```json
{
  "FFlagFixHumanoidNameOcclusionCacheTime": "True"
}
```

### Replace physics stats when isrenabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to replace physics stats when isrenabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagReplacePhysicsStatsWhenISREnabled`  
**Value:** `True`

```json
{
  "FFlagReplacePhysicsStatsWhenISREnabled": "True"
}
```

### Debug sim disable sorand force damping

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim disable sorand force damping. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimDisableSORAndForceDamping`  
**Value:** `True`

```json
{
  "DFFlagDebugSimDisableSORAndForceDamping": "True"
}
```

### Debug sim ldlprogram print build stats

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug sim ldlprogram print build stats. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSimLDLProgramPrintBuildStats`  
**Value:** `True`

```json
{
  "DFFlagDebugSimLDLProgramPrintBuildStats": "True"
}
```

## Interface

### Expchat878

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to expchat878. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEXPCHAT878`  
**Value:** `True`

```json
{
  "FFlagEXPCHAT878": "True"
}
```

### Voice chat4

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to voice chat4. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagVoiceChat4`  
**Value:** `True`

```json
{
  "DFFlagVoiceChat4": "True"
}
```

### No op chat api

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to no op chat api. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagNoOpChatAPI`  
**Value:** `True`

```json
{
  "DFFlagNoOpChatAPI": "True"
}
```

### Debug safe chat

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug safe chat. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugSafeChat`  
**Value:** `True`

```json
{
  "DFFlagDebugSafeChat": "True"
}
```

### Enable gui dev env

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable gui dev env. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableGuiDevEnv`  
**Value:** `True`

```json
{
  "FFlagEnableGuiDevEnv": "True"
}
```

### Enable require rbx

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable require rbx. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableRequireRbx`  
**Value:** `True`

```json
{
  "FFlagEnableRequireRbx": "True"
}
```

### User camera toggle

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to user camera toggle. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagUserCameraToggle`  
**Value:** `True`

```json
{
  "FFlagUserCameraToggle": "True"
}
```

### Scmget chat groups

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to scmget chat groups. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagSCMGetChatGroups`  
**Value:** `True`

```json
{
  "DFFlagSCMGetChatGroups": "True"
}
```

### Debug dont render ui

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug dont render ui. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugDontRenderUI`  
**Value:** `True`

```json
{
  "FFlagDebugDontRenderUI": "True"
}
```

### New camera controls

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to new camera controls. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagNewCameraControls`  
**Value:** `True`

```json
{
  "FFlagNewCameraControls": "True"
}
```

### Use voice attention

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to use voice attention. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagUseVoiceAttention`  
**Value:** `True`

```json
{
  "FFlagUseVoiceAttention": "True"
}
```

### User camera input dt

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to user camera input dt. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagUserCameraInputDt`  
**Value:** `True`

```json
{
  "FFlagUserCameraInputDt": "True"
}
```

### Relative gui enable5

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to relative gui enable5. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagRelativeGuiEnable5`  
**Value:** `True`

```json
{
  "FFlagRelativeGuiEnable5": "True"
}
```

### User vrcamera zoom fix

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to user vrcamera zoom fix. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagUserVRCameraZoomFix`  
**Value:** `True`

```json
{
  "FFlagUserVRCameraZoomFix": "True"
}
```

### User vrfollow camera2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to user vrfollow camera2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagUserVRFollowCamera2`  
**Value:** `True`

```json
{
  "FFlagUserVRFollowCamera2": "True"
}
```

### Badges write disabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to badges write disabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagBadgesWriteDisabled`  
**Value:** `True`

```json
{
  "DFFlagBadgesWriteDisabled": "True"
}
```

### Support ortho camera4

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to support ortho camera4. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagSupportOrthoCamera4`  
**Value:** `True`

```json
{
  "DFFlagSupportOrthoCamera4": "True"
}
```

### Enable cross exp voice3

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable cross exp voice3. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableCrossExpVoice3`  
**Value:** `True`

```json
{
  "FFlagEnableCrossExpVoice3": "True"
}
```

### Upgrade camera on paste

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to upgrade camera on paste. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagUpgradeCameraOnPaste`  
**Value:** `True`

```json
{
  "FFlagUpgradeCameraOnPaste": "True"
}
```

### User vrvehicle camera2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to user vrvehicle camera2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagUserVRVehicleCamera2`  
**Value:** `True`

```json
{
  "FFlagUserVRVehicleCamera2": "True"
}
```

### Voice force run on leave

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to voice force run on leave. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagVoiceForceRunOnLeave`  
**Value:** `True`

```json
{
  "FFlagVoiceForceRunOnLeave": "True"
}
```

### Chat reconcile access2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to chat reconcile access2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagChatReconcileAccess2`  
**Value:** `True`

```json
{
  "DFFlagChatReconcileAccess2": "True"
}
```

### Bubble chat settings api

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to bubble chat settings api. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagBubbleChatSettingsApi`  
**Value:** `True`

```json
{
  "FFlagBubbleChatSettingsApi": "True"
}
```

### Enable avatar creation5

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable avatar creation5. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableAvatarCreation5`  
**Value:** `True`

```json
{
  "FFlagEnableAvatarCreation5": "True"
}
```

### Enable camera by default

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable camera by default. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableCameraByDefault`  
**Value:** `True`

```json
{
  "FFlagEnableCameraByDefault": "True"
}
```

### Enable font subsystem14

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable font subsystem14. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableFontSubsystem14`  
**Value:** `True`

```json
{
  "FFlagEnableFontSubsystem14": "True"
}
```

### Enable quick game launch

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable quick game launch. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableQuickGameLaunch`  
**Value:** `True`

```json
{
  "FFlagEnableQuickGameLaunch": "True"
}
```

### User chat validate first

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to user chat validate first. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagUserChatValidateFirst`  
**Value:** `True`

```json
{
  "FFlagUserChatValidateFirst": "True"
}
```

### Voice fix rejoin failure

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to voice fix rejoin failure. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagVoiceFixRejoinFailure`  
**Value:** `True`

```json
{
  "FFlagVoiceFixRejoinFailure": "True"
}
```

### Voice handle sfu details

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to voice handle sfu details. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagVoiceHandleSfuDetails`  
**Value:** `True`

```json
{
  "FFlagVoiceHandleSfuDetails": "True"
}
```

### Enable require rbx lib mp

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable require rbx lib mp. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEnableRequireRbxLibMP`  
**Value:** `True`

```json
{
  "DFFlagEnableRequireRbxLibMP": "True"
}
```

### Uitexture uncompressed

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to uitexture uncompressed. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagUITextureUncompressed`  
**Value:** `True`

```json
{
  "DFFlagUITextureUncompressed": "True"
}
```

### Debug force chat disabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug force chat disabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugForceChatDisabled`  
**Value:** `True`

```json
{
  "FFlagDebugForceChatDisabled": "True"
}
```

### Enable system font check2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable system font check2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableSystemFontCheck2`  
**Value:** `True`

```json
{
  "FFlagEnableSystemFontCheck2": "True"
}
```

### Support ortho camera api2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to support ortho camera api2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagSupportOrthoCameraApi2`  
**Value:** `True`

```json
{
  "FFlagSupportOrthoCameraApi2": "True"
}
```

### Text chat receive policy2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to text chat receive policy2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTextChatReceivePolicy2`  
**Value:** `True`

```json
{
  "FFlagTextChatReceivePolicy2": "True"
}
```

### Text chat window use cache

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to text chat window use cache. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTextChatWindowUseCache`  
**Value:** `True`

```json
{
  "FFlagTextChatWindowUseCache": "True"
}
```

### User remove the camera api

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to user remove the camera api. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagUserRemoveTheCameraApi`  
**Value:** `True`

```json
{
  "FFlagUserRemoveTheCameraApi": "True"
}
```

### Voice chat domain 194846

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to voice chat domain 194846. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagVoiceChatDomain_194846`  
**Value:** `True`

```json
{
  "FFlagVoiceChatDomain_194846": "True"
}
```

### Voice chat sdp template v2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to voice chat sdp template v2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagVoiceChatSdpTemplateV2`  
**Value:** `True`

```json
{
  "FFlagVoiceChatSdpTemplateV2": "True"
}
```

### Voice disconnect signals

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to voice disconnect signals. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagVoiceDisconnectSignals`  
**Value:** `True`

```json
{
  "FFlagVoiceDisconnectSignals": "True"
}
```

### Voice stream switching17

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to voice stream switching17. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagVoiceStreamSwitching17`  
**Value:** `True`

```json
{
  "FFlagVoiceStreamSwitching17": "True"
}
```

### Voice use web rtcsession6

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to voice use web rtcsession6. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagVoiceUseWebRTCSession6`  
**Value:** `True`

```json
{
  "FFlagVoiceUseWebRTCSession6": "True"
}
```

### Debug voice chat posion v1

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug voice chat posion v1. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugVoiceChatPosionV1`  
**Value:** `True`

```json
{
  "DFFlagDebugVoiceChatPosionV1": "True"
}
```

### Debug voice profiler tags

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug voice profiler tags. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugVoiceProfilerTags`  
**Value:** `True`

```json
{
  "DFFlagDebugVoiceProfilerTags": "True"
}
```

### Enable text chat presets9

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable text chat presets9. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEnableTextChatPresets9`  
**Value:** `True`

```json
{
  "DFFlagEnableTextChatPresets9": "True"
}
```

### Debug voice chat roblox cli

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug voice chat roblox cli. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugVoiceChatRobloxCli`  
**Value:** `True`

```json
{
  "FFlagDebugVoiceChatRobloxCli": "True"
}
```

### Enable web view params type

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable web view params type. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableWebViewParamsType`  
**Value:** `True`

```json
{
  "FFlagEnableWebViewParamsType": "True"
}
```

### Moments user voice capture

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to moments user voice capture. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagMomentsUserVoiceCapture`  
**Value:** `True`

```json
{
  "FFlagMomentsUserVoiceCapture": "True"
}
```

### User current camera update

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to user current camera update. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagUserCurrentCameraUpdate`  
**Value:** `True`

```json
{
  "FFlagUserCurrentCameraUpdate": "True"
}
```

### Badge service enable stats

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to badge service enable stats. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagBadgeServiceEnableStats`  
**Value:** `True`

```json
{
  "DFFlagBadgeServiceEnableStats": "True"
}
```

### Debug fmod use voice driver

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug fmod use voice driver. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugFmodUseVoiceDriver`  
**Value:** `True`

```json
{
  "DFFlagDebugFmodUseVoiceDriver": "True"
}
```

### Enable in exp chat rewrite3

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable in exp chat rewrite3. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEnableInExpChatRewrite3`  
**Value:** `True`

```json
{
  "DFFlagEnableInExpChatRewrite3": "True"
}
```

### Enable in exp chat summary6

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable in exp chat summary6. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEnableInExpChatSummary6`  
**Value:** `True`

```json
{
  "DFFlagEnableInExpChatSummary6": "True"
}
```

### Uitexture pick mip levels2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to uitexture pick mip levels2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagUITexturePickMipLevels2`  
**Value:** `True`

```json
{
  "DFFlagUITexturePickMipLevels2": "True"
}
```

## Performance

### Debug display fps

> **Community reported** · **Client-side**
>
> Enables the client FPS display.

**Flag:** `FFlagDebugDisplayFPS`  
**Value:** `True`

```json
{
  "FFlagDebugDisplayFPS": "True"
}
```

### Enable preloading

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable preloading. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEnablePreloading`  
**Value:** `True`

```json
{
  "DFFlagEnablePreloading": "True"
}
```

### Debug lr disable cache

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug lr disable cache. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugLrDisableCache`  
**Value:** `True`

```json
{
  "DFFlagDebugLrDisableCache": "True"
}
```

### Cache is layers enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to cache is layers enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagCacheIsLayersEnabled`  
**Value:** `True`

```json
{
  "FFlagCacheIsLayersEnabled": "True"
}
```

### Enable fpsand frame time

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable fpsand frame time. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableFPSAndFrameTime`  
**Value:** `True`

```json
{
  "FFlagEnableFPSAndFrameTime": "True"
}
```

### Enable sound preloading

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable sound preloading. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEnableSoundPreloading`  
**Value:** `True`

```json
{
  "DFFlagEnableSoundPreloading": "True"
}
```

### Enable dmctwarm start job

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable dmctwarm start job. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableDMCTWarmStartJob`  
**Value:** `True`

```json
{
  "FFlagEnableDMCTWarmStartJob": "True"
}
```

### Log enable job segment sink2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to log enable job segment sink2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagLogEnableJobSegmentSink2`  
**Value:** `True`

```json
{
  "FFlagLogEnableJobSegmentSink2": "True"
}
```

### Add client fps data to tracer

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to add client fps data to tracer. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagAddClientFpsDataToTracer`  
**Value:** `True`

```json
{
  "DFFlagAddClientFpsDataToTracer": "True"
}
```

### Task scheduler heap compact

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to task scheduler heap compact. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagTaskSchedulerHeapCompact`  
**Value:** `True`

```json
{
  "DFFlagTaskSchedulerHeapCompact": "True"
}
```

### Enable preloaded from cache5

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable preloaded from cache5. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagEnablePreloadedFromCache5`  
**Value:** `True`

```json
{
  "DFFlagEnablePreloadedFromCache5": "True"
}
```

### Lc cache opt default enabled4

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to lc cache opt default enabled4. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagLcCacheOptDefaultEnabled4`  
**Value:** `True`

```json
{
  "DFFlagLcCacheOptDefaultEnabled4": "True"
}
```

### Task scheduler pin arbiters2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to task scheduler pin arbiters2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagTaskSchedulerPinArbiters2`  
**Value:** `True`

```json
{
  "DFFlagTaskSchedulerPinArbiters2": "True"
}
```

### Audio get world cframe enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to audio get world cframe enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagAudioGetWorldCFrameEnabled`  
**Value:** `True`

```json
{
  "FFlagAudioGetWorldCFrameEnabled": "True"
}
```

### Debug force streaming enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug force streaming enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugForceStreamingEnabled`  
**Value:** `True`

```json
{
  "DFFlagDebugForceStreamingEnabled": "True"
}
```

### File cache disable file buffer

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to file cache disable file buffer. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagFileCacheDisableFileBuffer`  
**Value:** `True`

```json
{
  "DFFlagFileCacheDisableFileBuffer": "True"
}
```

### Debug enable stream out to disk8

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug enable stream out to disk8. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugEnableStreamOutToDisk8`  
**Value:** `True`

```json
{
  "FFlagDebugEnableStreamOutToDisk8": "True"
}
```

### Enable net asset proxies cache3

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable net asset proxies cache3. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableNetAssetProxiesCache3`  
**Value:** `True`

```json
{
  "FFlagEnableNetAssetProxiesCache3": "True"
}
```

### Animation clip mem cache enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to animation clip mem cache enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagAnimationClipMemCacheEnabled`  
**Value:** `True`

```json
{
  "FFlagAnimationClipMemCacheEnabled": "True"
}
```

### Enable in experience rbxm cache2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable in experience rbxm cache2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableInExperienceRbxmCache2`  
**Value:** `True`

```json
{
  "FFlagEnableInExperienceRbxmCache2": "True"
}
```

### Task scheduler detach arbiters4

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to task scheduler detach arbiters4. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTaskSchedulerDetachArbiters4`  
**Value:** `True`

```json
{
  "FFlagTaskSchedulerDetachArbiters4": "True"
}
```

### Debug graphics enable wireframe

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug graphics enable wireframe. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugGraphicsEnableWireframe`  
**Value:** `True`

```json
{
  "DFFlagDebugGraphicsEnableWireframe": "True"
}
```

### Debug force base part cache always

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug force base part cache always. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugForceBasePartCacheAlways`  
**Value:** `True`

```json
{
  "DFFlagDebugForceBasePartCacheAlways": "True"
}
```

### Force compressed flag cache write

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to force compressed flag cache write. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagForceCompressedFlagCacheWrite`  
**Value:** `True`

```json
{
  "DFFlagForceCompressedFlagCacheWrite": "True"
}
```

### Enable pending receipts polling job

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable pending receipts polling job. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnablePendingReceiptsPollingJob`  
**Value:** `True`

```json
{
  "FFlagEnablePendingReceiptsPollingJob": "True"
}
```

### Task scheduler platform default fps

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to task scheduler platform default fps. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagTaskSchedulerPlatformDefaultFps`  
**Value:** `True`

```json
{
  "FFlagTaskSchedulerPlatformDefaultFps": "True"
}
```

### Add timer to client fps data in tracer

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to add timer to client fps data in tracer. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagAddTimerToClientFpsDataInTracer`  
**Value:** `True`

```json
{
  "DFFlagAddTimerToClientFpsDataInTracer": "True"
}
```

### Audio speech to text enable streaming

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to audio speech to text enable streaming. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagAudioSpeechToTextEnableStreaming`  
**Value:** `True`

```json
{
  "FFlagAudioSpeechToTextEnableStreaming": "True"
}
```

### Debug enable streamline annotations

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug enable streamline annotations. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugEnableStreamlineAnnotations`  
**Value:** `True`

```json
{
  "FFlagDebugEnableStreamlineAnnotations": "True"
}
```

### Enable dmctparallel property writes

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable dmctparallel property writes. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableDMCTParallelPropertyWrites`  
**Value:** `True`

```json
{
  "FFlagEnableDMCTParallelPropertyWrites": "True"
}
```

### Asset preloading url version enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to asset preloading url version enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagAssetPreloadingUrlVersionEnabled`  
**Value:** `True`

```json
{
  "DFFlagAssetPreloadingUrlVersionEnabled": "True"
}
```

### Frmenable external frame time target

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to frmenable external frame time target. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagFRMEnableExternalFrameTimeTarget`  
**Value:** `True`

```json
{
  "DFFlagFRMEnableExternalFrameTimeTarget": "True"
}
```

### Disable solver ldlcache memory v2 stat

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to disable solver ldlcache memory v2 stat. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDisableSolverLDLCacheMemoryV2Stat`  
**Value:** `True`

```json
{
  "FFlagDisableSolverLDLCacheMemoryV2Stat": "True"
}
```

### Lua app games page preloading disabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to lua app games page preloading disabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagLuaAppGamesPagePreloadingDisabled`  
**Value:** `True`

```json
{
  "FFlagLuaAppGamesPagePreloadingDisabled": "True"
}
```

### Asset preloading url version enabled2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to asset preloading url version enabled2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagAssetPreloadingUrlVersionEnabled2`  
**Value:** `True`

```json
{
  "DFFlagAssetPreloadingUrlVersionEnabled2": "True"
}
```

## Debug

### Debug disable drs

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug disable drs. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugDisableDRS`  
**Value:** `True`

```json
{
  "FFlagDebugDisableDRS": "True"
}
```

### Debug draw enable

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug draw enable. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugDrawEnable`  
**Value:** `True`

```json
{
  "DFFlagDebugDrawEnable": "True"
}
```

### Input debug enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to input debug enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagInputDebugEnabled`  
**Value:** `True`

```json
{
  "FFlagInputDebugEnabled": "True"
}
```

### Debug draw bvh nodes

> **Community reported** · **Client-side**
>
> Draws broad-volume hierarchy nodes used by collision queries.

**Flag:** `DFFlagDebugDrawBvhNodes`  
**Value:** `True`

```json
{
  "DFFlagDebugDrawBvhNodes": "True"
}
```

### Debug force aniso off

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug force aniso off. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugForceAnisoOff`  
**Value:** `True`

```json
{
  "DFFlagDebugForceAnisoOff": "True"
}
```

### Debug adorns disabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug adorns disabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugAdornsDisabled`  
**Value:** `True`

```json
{
  "FFlagDebugAdornsDisabled": "True"
}
```

### Debug disable codegen

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug disable codegen. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugDisableCodegen`  
**Value:** `True`

```json
{
  "FFlagDebugDisableCodegen": "True"
}
```

### Debug draw block names

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug draw block names. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugDrawBlockNames`  
**Value:** `True`

```json
{
  "DFFlagDebugDrawBlockNames": "True"
}
```

### Debug rrforce eligible

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug rrforce eligible. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugRRForceEligible`  
**Value:** `True`

```json
{
  "FFlagDebugRRForceEligible": "True"
}
```

### Debug draw3d audio info

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug draw3d audio info. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugDraw3dAudioInfo`  
**Value:** `True`

```json
{
  "DFFlagDebugDraw3dAudioInfo": "True"
}
```

### Debug enable vremulator

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug enable vremulator. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugEnableVREmulator`  
**Value:** `True`

```json
{
  "FFlagDebugEnableVREmulator": "True"
}
```

### Debug force generate hsr

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug force generate hsr. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugForceGenerateHSR`  
**Value:** `True`

```json
{
  "FFlagDebugForceGenerateHSR": "True"
}
```

### Debug draw flat mid phase

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug draw flat mid phase. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugDrawFlatMidPhase`  
**Value:** `True`

```json
{
  "DFFlagDebugDrawFlatMidPhase": "True"
}
```

### Debug slim force show slim

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug slim force show slim. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugSlimForceShowSlim`  
**Value:** `True`

```json
{
  "FFlagDebugSlimForceShowSlim": "True"
}
```

### Debug nano profiler enable

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug nano profiler enable. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugNanoProfilerEnable`  
**Value:** `True`

```json
{
  "FFlagDebugNanoProfilerEnable": "True"
}
```

### Debug force packet hashes2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug force packet hashes2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugForcePacketHashes2`  
**Value:** `True`

```json
{
  "DFFlagDebugForcePacketHashes2": "True"
}
```

### Debug enable aurora service

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug enable aurora service. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugEnableAuroraService`  
**Value:** `True`

```json
{
  "FFlagDebugEnableAuroraService": "True"
}
```

### Debug force adaptive radius

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug force adaptive radius. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugForceAdaptiveRadius`  
**Value:** `True`

```json
{
  "FFlagDebugForceAdaptiveRadius": "True"
}
```

### Enable collection debugger

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to enable collection debugger. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagEnableCollectionDebugger`  
**Value:** `True`

```json
{
  "FFlagEnableCollectionDebugger": "True"
}
```

### Debug aurora force try again

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug aurora force try again. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugAuroraForceTryAgain`  
**Value:** `True`

```json
{
  "DFFlagDebugAuroraForceTryAgain": "True"
}
```

### Debug draw broad phase aabbs

> **Community reported** · **Client-side**
>
> Draws broad-phase physics bounding boxes for debugging.

**Flag:** `DFFlagDebugDrawBroadPhaseAABBs`  
**Value:** `True`

```json
{
  "DFFlagDebugDrawBroadPhaseAABBs": "True"
}
```

### Debug enable close fmod logs

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug enable close fmod logs. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugEnableCloseFmodLogs`  
**Value:** `True`

```json
{
  "DFFlagDebugEnableCloseFmodLogs": "True"
}
```

### Debug enable phase tracking

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug enable phase tracking. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugEnablePhaseTracking`  
**Value:** `True`

```json
{
  "DFFlagDebugEnablePhaseTracking": "True"
}
```

### Debug enable romark service

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug enable romark service. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugEnableRomarkService`  
**Value:** `True`

```json
{
  "DFFlagDebugEnableRomarkService": "True"
}
```

### Debug draw nav truss climbing

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug draw nav truss climbing. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugDrawNavTrussClimbing`  
**Value:** `True`

```json
{
  "FFlagDebugDrawNavTrussClimbing": "True"
}
```

### Debug enable bootcamp plugin

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug enable bootcamp plugin. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugEnableBootcampPlugin`  
**Value:** `True`

```json
{
  "FFlagDebugEnableBootcampPlugin": "True"
}
```

### Debug stratus force eligible

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug stratus force eligible. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugStratusForceEligible`  
**Value:** `True`

```json
{
  "FFlagDebugStratusForceEligible": "True"
}
```

### Debug disable180 degree flip

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug disable180 degree flip. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugDisable180DegreeFlip`  
**Value:** `True`

```json
{
  "DFFlagDebugDisable180DegreeFlip": "True"
}
```

### Debug disable script timeout

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug disable script timeout. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugDisableScriptTimeout`  
**Value:** `True`

```json
{
  "DFFlagDebugDisableScriptTimeout": "True"
}
```

### Debug network profiler force

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug network profiler force. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugNetworkProfilerForce`  
**Value:** `True`

```json
{
  "DFFlagDebugNetworkProfilerForce": "True"
}
```

### Visualize levitation forces

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to visualize levitation forces. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagVisualizeLevitationForces`  
**Value:** `True`

```json
{
  "DFFlagVisualizeLevitationForces": "True"
}
```

### Debug enable example protocol

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug enable example protocol. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugEnableExampleProtocol`  
**Value:** `True`

```json
{
  "FFlagDebugEnableExampleProtocol": "True"
}
```

### Debug force set inspector mode

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug force set inspector mode. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugForceSetInspectorMode`  
**Value:** `True`

```json
{
  "FFlagDebugForceSetInspectorMode": "True"
}
```

### Debug graphics disable open gl

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug graphics disable open gl. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugGraphicsDisableOpenGL`  
**Value:** `True`

```json
{
  "FFlagDebugGraphicsDisableOpenGL": "True"
}
```

### Debug graphics disable vulkan

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug graphics disable vulkan. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugGraphicsDisableVulkan`  
**Value:** `True`

```json
{
  "FFlagDebugGraphicsDisableVulkan": "True"
}
```

### Debug script coverage enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug script coverage enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugScriptCoverageEnabled`  
**Value:** `True`

```json
{
  "FFlagDebugScriptCoverageEnabled": "True"
}
```

### Debug script profiler enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug script profiler enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugScriptProfilerEnabled`  
**Value:** `True`

```json
{
  "FFlagDebugScriptProfilerEnabled": "True"
}
```

### Debug draw volumetric emitter

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug draw volumetric emitter. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugDrawVolumetricEmitter`  
**Value:** `True`

```json
{
  "DFFlagDebugDrawVolumetricEmitter": "True"
}
```

### Debug draw volumetric panning

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug draw volumetric panning. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugDrawVolumetricPanning`  
**Value:** `True`

```json
{
  "DFFlagDebugDrawVolumetricPanning": "True"
}
```

### Debug enable timeline profiler

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug enable timeline profiler. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugEnableTimelineProfiler`  
**Value:** `True`

```json
{
  "FFlagDebugEnableTimelineProfiler": "True"
}
```

### Debug script debugging enabled

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug script debugging enabled. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugScriptDebuggingEnabled`  
**Value:** `True`

```json
{
  "FFlagDebugScriptDebuggingEnabled": "True"
}
```

### Debug vulkan disable pre rotate

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug vulkan disable pre rotate. The exact gameplay effect is build- and experience-dependent.

**Flag:** `FFlagDebugVulkanDisablePreRotate`  
**Value:** `True`

```json
{
  "FFlagDebugVulkanDisablePreRotate": "True"
}
```

### Debug disable vtnoise blending

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug disable vtnoise blending. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugDisableVTNoiseBlending`  
**Value:** `True`

```json
{
  "DFFlagDebugDisableVTNoiseBlending": "True"
}
```

### Debug enable remote profiling2

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug enable remote profiling2. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugEnableRemoteProfiling2`  
**Value:** `True`

```json
{
  "DFFlagDebugEnableRemoteProfiling2": "True"
}
```

### Debug video enable ixp playlist

> **Name-derived; runtime unverified** · **Client-side**
>
> Engine toggle related to debug video enable ixp playlist. The exact gameplay effect is build- and experience-dependent.

**Flag:** `DFFlagDebugVideoEnableIxpPlaylist`  
**Value:** `True`

```json
{
  "DFFlagDebugVideoEnableIxpPlaylist": "True"
}
```

## Category bundles

- [`visuals-all.json`](configs/visuals-all.json)
- [`physics-all.json`](configs/physics-all.json)
- [`interface-all.json`](configs/interface-all.json)
- [`performance-all.json`](configs/performance-all.json)
- [`debug-all.json`](configs/debug-all.json)

## Verification

Detailed provenance and confidence mapping: [`sources/VERIFICATION.md`](sources/VERIFICATION.md).

## Sources

- Vexor dump: https://getvexor.fyi/fflagshex.json
- Roblox Client Tracker: https://github.com/MaximumADHD/Roblox-Client-Tracker/blob/roblox/FVariables.txt
- Community reference: https://github.com/Dthesle/RBXFFLAGS/blob/main/README.md

## Excluded

Telemetry-only, crash, HTTP-budget, purchase, authentication, moderation, server-only and clearly irrelevant flags were excluded. Flags that did not exist in both the Vexor build and the current variable tracker were excluded from the published catalog.
