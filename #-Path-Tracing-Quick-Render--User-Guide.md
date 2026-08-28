# Path Tracing Quick Render 1.3.0 User Guide

## 1. Scope

Path Tracing Quick Render is an Editor-only plugin for Unreal Engine 5.6, 5.7, and 5.8 on Win64. It provides single-frame Path Tracing preview, viewport PNG capture, and an isolated Movie Render Queue final PNG workflow.

It is not a runtime feature for packaged games.

## 2. Installation

1. Close Unreal Editor.
2. Select the package matching the project's engine version: `UE5.6`, `UE5.7`, or `UE5.8`.
3. Copy the plugin to:

   ```text
   <Project>/Plugins/PathTracingQuickRender/
   ```

4. Confirm that the directory directly contains:

   ```text
   PathTracingQuickRender.uplugin
   Binaries/
   Source/
   ```

5. Start the project and enable the plugin under **Edit > Plugins**.
6. If Unreal reports that the module was built for another engine, install the correct package. Do not load a UE 5.7 or 5.8 DLL in UE 5.6.

## 3. Requirements

- Windows 10/11.
- A DXR-capable NVIDIA, AMD, or Intel GPU with a compatible driver.
- DirectX 12.
- Hardware Ray Tracing, Path Tracing, and Compute Skin Cache enabled.
- Movie Render Pipeline available.
- A saved current map; loaded World Partition external actors must also be saved.

Open the panel and verify that project configuration, runtime Path Tracing, and RHI status are valid. If project settings are missing, click **Write Required Project Settings**, save, and restart the editor.

## 4. Opening the panel

Use:

```text
Window > Path Tracing Quick Render
```

The top bar switches between English, Chinese, and Japanese. Language and regular settings are stored in the local editor configuration.

Opening the panel returns editor viewports to Lit as a safe baseline. The middle area is scrollable and collapsible; status, progress, and cancellation controls remain visible at the bottom.

## 5. First-use workflow

1. Frame the final shot in a perspective level viewport.
2. Verify the GPU, memory, active perspective viewport, and camera source under **Environment and Target**.
3. Enable the Path Tracing viewport preview.
4. Start with **Draft** or **Preview** and wait for accumulation.
5. Check framing, lighting, exposure, materials, Nanite detail, and foliage visibility.
6. Select an output resolution.
7. Apply the safe recommendation.
8. Use Quick Capture for a preview record or Final Render for deterministic MRQ sampling.

## 6. Quality presets and advanced parameters

| Preset | SPP | Maximum bounces | Use |
| --- | ---: | ---: | --- |
| Draft | 64 | 4 | Fast framing and material checks |
| Preview | 256 | 8 | Routine lighting preview |
| Balanced | 512 | 12 | General final-image starting point |
| Smart Final | Automatic | Automatic | Hardware- and resolution-aware recommendation |

- **Samples Per Pixel:** MRQ Spatial Sample Count; temporal sampling is fixed to 1.
- **Maximum Bounces:** maximum path depth.
- **Filter Width:** Path Tracer reconstruction-filter width, not denoiser radius.
- **Maximum Path Intensity:** clamps very bright paths to reduce fireflies; `-1` disables the clamp.
- **Denoiser:** runs after accumulation completes.
- **Visible Lights:** allows light-source geometry to be visible to camera rays.
- **Emissive Lighting:** allows emissive materials to contribute lighting when the engine CVar is available.
- **Reference Atmosphere:** uses a more accurate and more expensive atmosphere model.

Changing an advanced value clears the active preset selection.

## 7. Quick Capture

Quick Capture reuses the current editor viewport accumulation and is intended for framing checks and temporary delivery.

Recommended procedure:

1. Keep **Use Viewport Resolution** enabled.
2. Set a 2–10 second accumulation delay.
3. Click **Quick Capture**.

Windows Editor output directory:

```text
<Project>/Saved/Screenshots/WindowsEditor/
```

The platform subdirectory may vary with the running target. The plugin normalizes the path to an absolute filesystem path before creating, displaying, or opening it. It reports success only after the PNG appears and restores the editor's previous High Resolution Screenshot crop, mask, HDR, and filename state.

Using a custom resolution rebuilds capture buffers. Use Final Render when repeatable full sampling matters.

## 8. Final Render

Final Render uses a transient Level Sequence, temporary MRQ Queue, one-frame job, and PIE Executor.

1. Select the output resolution.
2. Choose the active viewport camera or select a Camera Actor / Cine Camera Actor and enable the selected-camera option.
3. Select a quality preset or edit advanced parameters.
4. Keep automatic tiling enabled for high resolutions.
5. Click **Start Final Render**.
6. Save the current map when prompted.
7. Monitor progress at the bottom of the panel; use Cancel when required.

Output directory:

```text
<Project>/Saved/MovieRenders/PathTracingQuickRender/
```

The plugin creates a timestamped, collision-resistant filename and does not overwrite existing output. It does not clear or insert jobs into the user's MRQ queue and does not create persistent assets under `/Game`.

The save guard prompts for dirty map packages, then verifies that the map and loaded external-actor packages have valid disk paths and are no longer dirty. Cancelling the save prevents MRQ from starting.

Final Render uses 8 engine warm-up frames. They prepare shaders and RTPSOs but do not contribute samples to final Path Tracer accumulation.

## 9. High-resolution tiling and exposure

Automatic tiling normally selects 2 × 2 at 4K or when VRAM headroom is limited, and up to 4 × 4 for very high resolutions. Manual tiling supports 1–8 tiles per axis.

When tiling is active, version 1.3.0:

- allocates view history for each tile;
- pages persistent GPU history to system memory;
- uses 10% overlap;
- limits the approximate `TileCount² × SPP` work submitted in one output-frame batch.

Per-tile history is needed for Unreal's automatic exposure. Disabling it may produce unsupported exposure warnings or black output. If memory is insufficient, reduce resolution or SPP instead of disabling the history mechanism.

## 10. Smart Safety and Expert Mode

The plugin reads the DXGI VRAM budget and system-memory headroom every two seconds and rechecks them immediately before final rendering.

Hard blocks include:

- unavailable live VRAM-budget data;
- insufficient VRAM safety margin;
- less than 6 GB of available system memory;
- more than 8192 pixels on one side or more than 8K total pixels;
- more than 8192 SPP, 32 bounces, or 8 × 8 tiles.

Expert Mode only bypasses the high-workload classification. It still requires confirmation and cannot bypass hard resource or absolute parameter limits.

During rendering, the watchdog requests cancellation below 2 GB available system memory or 1 GB VRAM headroom. If the previous editor session ended with an unfinished plugin render, the next panel launch restores safer sampling, bounce, and tiling values and disables Expert Mode.

## 11. Resource behavior after rendering

While MRQ runs, the plugin suspends viewport Path Tracing. On completion, failure, or cancellation, it:

- leaves the viewport in Lit instead of immediately restarting Path Tracing;
- restores temporary OIT and MRQ CVar state;
- unbinds executor delegates;
- releases the transient sequence, queue, job, and executor;
- requests a full Unreal GC.

Unreal may retain shader, PSO, texture-streaming, and D3D12 resource-pool caches. A stable post-render plateau is usually expected. Investigate a leak only when repeated identical renders cause continuing stepwise growth.

## 12. Camera and output framing

- The active viewport camera copies location, rotation, and horizontal FOV, then adapts cine-camera filmback to the requested aspect ratio.
- Selected-camera mode supports Camera Actor and Cine Camera Actor.
- Presets include 1080p, 1440p, 4K, and 1080 × 1920 portrait.
- Aspect lock preserves the previous aspect ratio when width or height changes.

## 13. Preflight checklist and safety limits

Before a final render:

1. Save the map and World Partition external actors.
2. Validate the camera, exposure, materials, and special content with Draft or Preview.
3. Wait until shader compilation has stabilized.
4. Close other applications using significant VRAM or RAM.
5. Resolve any red Smart Safety block.
6. Keep automatic tiling enabled for 4K or larger output.
7. Do not combine high resolution, high SPP, high bounces, heavy Groom, and thousands of WPO instances in the first test.

The safety model evaluates memory and numeric workload. It cannot know the exact number of shaders that a scene will compile or fully predict dynamic BLAS, driver, and third-party-plugin costs. If the game or render thread is blocked by a long synchronous task, watchdog cancellation may also be delayed. Scale up in stages:

```text
1080p Draft > 1080p Preview > target resolution with safe recommendation > increase SPP gradually
```

## 14. Nanite, InstancedFoliageActor, and special content

### 14.1 Instanced foliage support

`InstancedFoliageActor` is supported through its foliage ISM/HISM components. Missing foliage normally indicates component visibility, instance culling, WPO, or Nanite representation issues rather than an unsupported actor class.

Check in this order:

1. Enable **Visible in Ray Tracing** on the relevant component.
2. For wind, enable **Evaluate World Position Offset** and **Evaluate World Position Offset in Ray Tracing**.
3. For masked Nanite foliage, inspect the advanced **Force Nanite for Masked** property where exposed. It can force the masked Nanite path but cannot restore geometry already removed from a fallback mesh.
4. Check Foliage Type, component, and distance-culling settings.
5. Verify effective CVar values after startup; console history only proves that a command was entered, not that it persisted into a new editor or render process.

### 14.2 Startup configuration

Close Unreal Editor and merge the following into the existing `[SystemSettings]` section of `<Project>/Config/DefaultEngine.ini`:

```ini
[SystemSettings]
r.RayTracing.Nanite.Mode=1
r.RayTracing.Geometry.NaniteProxies=1
r.Nanite.AllowMaskedMaterials=1
r.RayTracing.Geometry.InstancedStaticMeshes=1
r.RayTracing.Geometry.InstancedStaticMeshes.MinLOD=0
r.RayTracing.Geometry.InstancedStaticMeshes.Culling=0
r.RayTracing.Geometry.InstancedStaticMeshes.EvaluateWPO=-1
r.RayTracing.Geometry.NaniteProxies.WPO=1
```

If `[SystemSettings]` already exists, add only the key/value entries and do not create a duplicate section. Save and fully restart Unreal Editor.

Treat `r.RayTracing.Nanite.Mode=1` as a startup-level experimental setting. Do not repeatedly switch from 0 to 1 after a complex scene has loaded and ray-tracing geometry has registered. Local UE 5.6.1 validation reproduced a Renderer assertion when switching live, while pre-setting the value before map load allowed the map to load normally.

`EvaluateWPO=-1` enables ray-tracing WPO only for components that opt in. WPO for thousands of foliage instances increases dynamic BLAS work and memory pressure. For a static final image, compare against value `0` to determine whether the WPO path causes the failure.

### 14.3 Reduced or missing Nanite detail

By default, Path Tracer uses the Nanite Fallback Mesh. `MinLOD=0` controls traditional instance LOD but cannot recover triangles removed while the fallback representation was built.

Options:

- Use startup-level `r.RayTracing.Nanite.Mode=1` for the experimental native Nanite ray-tracing representation.
- If native mode is unavailable, lower Fallback Relative Error or increase Fallback Triangle Percent in the Static Mesh. This changes the asset and increases memory.
- Thin grass cards, leaves, and very small scaled instances are particularly likely to disappear when fallback error is high.

The plugin does not rebuild or modify mesh fallback data and does not rewrite materials.

### 14.4 Special-content matrix

| Content | Notes |
| --- | --- |
| HDRI Backdrop | Not directly compatible with Path Tracer; use a textured Sky Light. |
| Water Geometry | Requires `r.RayTracing.Geometry.Water 1`; validate material appearance per scene. |
| Groom / Hair | Supported but resource-intensive and partly experimental; heavy Grooms can time out acceleration-structure builds. |
| Volumetric Cloud | Supported starting with UE 5.6; accurate multiple scattering substantially increases render time. |
| Volumetric Fog | Use Exponential Height Fog with Volumetric Fog enabled; not every non-physical control has an equivalent result. |
| Niagara / skinned animation / dynamic WPO | May streak during viewport accumulation; use MRQ for final output. |
| Substrate | Initial support; validate each material and engine version. |
| Heterogeneous Volumes / Sparse Volume Textures | Partial or initial support with high resource costs. |
| Decals | Decal Actors and Mesh Decals are supported; validate the material path. |
| Cable and third-party custom components | Depend on whether the component submits valid ray-tracing geometry; this plugin cannot provide a missing third-party scene proxy. |

Epic's support table is not an exhaustive list of every engine feature. Validate the scene independently in each target UE 5.6, 5.7, and 5.8 package.

## 15. Troubleshooting

### Final Render is disabled

Check the environment, active perspective viewport, saved map state, memory headroom, current risk detail, and whether another MRQ or capture task is running.

### Tiled 4K output is black

Use the matching 1.3.0 package. Older binaries may not allocate per-tile history. Close the editor, reinstall the correct package, and remove stale plugin `Binaries` and `Intermediate` only when replacing a mismatched build.

### The selected camera is ignored

With selected-camera mode enabled, select a Camera Actor or Cine Camera Actor in the World Outliner. Disable the option to copy the active perspective viewport instead.

### Foliage disappears

Verify the startup configuration, Visible in Ray Tracing, culling, WPO, and Nanite fallback/native mode. `MinLOD=0` alone cannot restore fallback geometry.

### The first render appears frozen

The first pass may compile many shaders/RTPSOs and build acceleration structures. Cancel the high-quality job, complete a low-resolution Draft warm-up, wait for shader compilation, and scale up gradually.

### Memory does not immediately return

Compare stable values across repeated identical renders. Unreal and the driver retain caches; investigate only continuing stepwise growth.

## 16. Logs and diagnostic evidence

When reporting a failure, collect:

- the complete Output Log section from button click through failure;
- exact engine version, GPU, and driver;
- resolution, SPP, bounce, tile, and denoiser values;
- the panel's VRAM budget, usage, headroom, and system-memory figures;
- object type, Static Mesh, material, Nanite, WPO, and Visible in Ray Tracing state;
- the current editor log under `<Project>/Saved/Logs/`.

For ray-tracing geometry costs, Unreal commands such as `D3D12.DumpRayTracingGeometries` can provide allocation evidence. They may produce substantial log output, so use them briefly in the reproduction scene.

### Documentation and validation scope

- This guide describes features implemented by the local 1.3.0 source.
- [VALIDATION_REPORT_1.3.0.md](VALIDATION_REPORT_1.3.0.md) records build and automation validation scope.
- [TEST_REPORT.md](TEST_REPORT.md) is the historical 1.2.0 report.
- Compatibility notes follow Epic's [Path Tracer](https://dev.epicgames.com/documentation/en-us/unreal-engine/path-tracer-in-unreal-engine) and [Ray Tracing Performance Guide](https://dev.epicgames.com/documentation/en-us/unreal-engine/ray-tracing-performance-guide-in-unreal-engine); experimental behavior may change between minor engine releases.

## 17. Uninstall

1. Close Unreal Editor.
2. Delete `<Project>/Plugins/PathTracingQuickRender/`.
3. If the project no longer uses Path Tracing, manually restore the project's Hardware Ray Tracing, Path Tracing, and Compute Skin Cache settings as appropriate.

The plugin creates no persistent assets under `/Game`. Output remains under `Saved` and can be removed separately.
