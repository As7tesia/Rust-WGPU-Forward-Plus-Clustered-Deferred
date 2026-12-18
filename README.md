Rust + wgpu Forward+ and Clustered Deferred Shading
===================================================

**University of Pennsylvania, CIS 565: GPU Programming and Architecture, Project 4**

* Yichen Huang
    - [LinkedIn](https://www.linkedin.com/in/yichen-huang-970b582bb/), [personal website](https://as7tesia.com/)
* Tested on: Windows 11, AMD Ryzen 5950X @ 4.3GHz (PBO Off), 64GB RAM (3200 MT/s), RTX 3090 24GB; native on Vulkan, web on Zen 1.23 and Chromium

### [Live WebGPU demo](https://as7tesia.github.io/Rust-WGPU-Forward-Plus-Clustered-Deferred/)
*(needs a browser with WebGPU support)*

[![Sponza with 2000 lights, clustered deferred](img/readme/cover.jpg)](https://as7tesia.github.io/Rust-WGPU-Forward-Plus-Clustered-Deferred/)

### Demo

![Demo](img/readme/demo.gif)

The full 45-second 60 fps video, with all three renderers, light count scaling up to 5000, and the debug views, is at [img/readme/demo.mp4](img/readme/demo.mp4).

## Overview

This project renders Sponza with up to 5000 moving point lights across three pipelines: a naive forward baseline, Forward+, and Clustered Deferred shading, built for CIS 5650 at the University of Pennsylvania. Instead of writing it in TypeScript, I ported the starter project to Rust with `wgpu` so the exact same codebase compiles both natively (Vulkan or DX12) and to WebAssembly + WebGPU in the browser.

## Architecture

Every frame starts by animating the point lights on the GPU. For Forward+ and Clustered Deferred, a second compute pass bins lights into a 3D frustum grid before shading branches into whichever render mode is active.

```mermaid
flowchart LR
    MOVE["Move lights<br/>(compute)"] --> CLUST["Cluster lights into<br/>3D frustum grid (compute)"]
    MOVE -- "Naive" --> NAIVE["Forward draw<br/>(loop all lights)"]

    subgraph Clustered["Clustered Shading"]
        direction LR
        CLUST -- "Forward+" --> FPLUS["Forward draw<br/>(shade from cluster)"]
        CLUST -- "Deferred" --> GBUF["G-buffer pass<br/>(albedo, normal, pos)"]
        GBUF --> FULL["Fullscreen pass<br/>(shade from cluster)"]
    end

    NAIVE --> UI["UI overlay &amp;<br/>present"]
    FPLUS --> UI
    FULL --> UI

    classDef context fill:transparent,stroke:#88888899,stroke-dasharray:4 3,color:#777777
    classDef comp fill:#76b9002e,stroke:#76b900,stroke-width:1.5px
    classDef gfx fill:#a41e222e,stroke:#a41e22,stroke-width:1.5px
    class UI context
    class MOVE,CLUST comp
    class NAIVE,FPLUS,GBUF,FULL gfx
```

*Green: GPU compute passes (light movement and clustering). Red: shading pipelines. Dashed: UI overlay and present.*

Both Forward+ and the Clustered Deferred fullscreen pass share the exact same cluster lookup, lighting loop, and debug visualizations, so any performance difference between them comes strictly from their rendering architecture rather than shader differences.

## Frustum Clustering

In naive forward shading, every shaded fragment loops over every single light in the scene, even when almost all of those lights are far out of range. At 5000 lights, that turns into a massive amount of wasted work.

Clustered shading fixes this by slicing the camera's view frustum into a 3D grid of clusters (currently `16 x 8 x 24`, or 3072 clusters total). Each cluster stores a short list of only the lights that can actually reach it, so a fragment only needs to find which cluster it sits in and loop over that small subset.

The screen X and Y axes are split linearly into uniform tiles, while depth along Z is split **exponentially** between the near and far planes. Linear depth slices would waste most of the resolution on empty background space and cram the entire foreground into one or two huge slices. Exponential slices stay thin close to the camera (where geometry fills the screen) and widen out toward the far plane.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/readme/fig-frustum-clusters-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="img/readme/fig-frustum-clusters-light.svg">
    <img alt="Camera view frustum partitioned into linear XY screen tiles and exponential depth slices" src="img/readme/fig-frustum-clusters-dark.svg">
  </picture>
</p>

One catch shows up right away on Sponza: the camera's far plane sits at 1000, while Sponza itself is less than 40 units across, so roughly the back half of those exponential slices hold nothing at all. Tightening the cluster depth range down to 50 packs all 24 slices across the actual scene and immediately cuts Forward+ frame time by 10%.

## Light-Centric Assignment

There are two ways to build the cluster light lists on the GPU: launch one thread per cluster and loop over all lights, or launch one thread per light and scatter that light into whichever clusters it touches.

I went with **one thread per light**. With 3072 clusters and 5000 lights, checking every light against every cluster would do over 15 million intersection tests every frame. Going light-first means each thread only visits the handful of clusters its light actually overlaps.

For each light, its compute thread moves the light into view space, finds the Z-slice range covered by its radius, and projects the 8 corners of the light sphere's view-space bounding box to find the min and max screen tiles. Then it loops over that small 3D box of clusters and claims a slot in each one with an atomic add on the cluster's count.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/readme/fig-light-scatter-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="img/readme/fig-light-scatter-light.svg">
    <img alt="Light-centric scatter clustering from a light bounding box into separate counts and index buffers" src="img/readme/fig-light-scatter-dark.svg">
  </picture>
</p>

There are two practical tradeoffs to doing it this way:

- **Conservative bounding box**: projecting a box around the light sphere means corner tiles that touch the box (but not the sphere itself) still receive the light. That adds a little extra shading work, which is much better than accidentally dropping lights at tile edges.
- **Lights reaching behind the camera**: if a light's bounding box crosses behind the camera plane, perspective projection flips signs and produces bogus screen coordinates. In that edge case, the thread just falls back to scattering across the full screen in X and Y for its valid Z slices.

On the memory side, the per-cluster counts and the light index lists are stored as **two separate buffers** (SoA instead of AoS). That avoids clearing the entire light index buffer every frame: only the tiny counts buffer (~12 KB) is zeroed before clustering, while the large index buffer (~24 MB) is left dirty because shading shaders stop reading at each cluster's count.

## Forward+ vs Clustered Deferred

Once the cluster buffers are built, the two clustered renderers trade off overdraw against G-buffer bandwidth:

- **Forward+** draws the scene in a single geometry pass, looks up the fragment's cluster from its world position and view depth, and loops over that cluster's lights directly. The downside here is that there is no depth prepass, so any fragment that passes the depth test early and later gets covered by closer geometry still paid to run the full cluster lighting loop.
- **Clustered Deferred** splits geometry and lighting into two passes. First, a geometry pass draws Sponza with no lighting at all and writes three G-buffer textures (albedo with an alpha coverage flag, world normal, and world position). Second, a single fullscreen triangle reads those textures back, skips empty sky pixels, and runs the exact same clustered lighting loop once per visible pixel.

| Albedo | Normal | World position |
|:---:|:---:|:---:|
| ![Albedo](img/readme/gbuffer_albedo.jpg) | ![Normal](img/readme/gbuffer_normal.jpg) | ![World position](img/readme/gbuffer_position.jpg) |

- **Albedo**: `Rgba8Unorm` (4 bytes/pixel)
- **Normal**: `Rgba16Float` (8 bytes/pixel)
- **World position**: `Rgba32Float` (16 bytes/pixel)

That adds up to 28 bytes per pixel, or about 40 MB of G-buffer storage at 1600x900. Storing full 32-bit world position is simple to debug, though it accounts for more than half of the G-buffer bandwidth. Reconstructing world position from the depth buffer and inverse projection instead would cut that down significantly, and would probably push the crossover point where Deferred beats Forward+ even lower.

## Debug Views & The 5000-Light Overflow

To verify that clustering was never dropping lights or mapping tiles wrong, I built three debug visualizations directly into the shared lighting pass. Shown at 500 lights:

| Lights per cluster | Cluster coordinates |
|:---:|:---:|
| ![Lights per cluster](img/readme/debug_light_count.png) | ![Cluster coordinates](img/readme/debug_clusters.png) |

- **Lights per cluster**: blue to red for 0 to 128 lights, black for zero, and bright magenta if a cluster overflows its per-cluster light cap.
- **Cluster coordinates**: maps cluster X, Y, and Z slice index directly to RGB so tile boundaries and depth slices are visible at a glance.
- **Exact diff**: renders the clustered lighting minus brute-force shading over all lights, amplified 1000x. A bug-free frame is completely black.

Those debug views immediately caught an overflow once I pushed the scene to 5000 lights. The per-cluster cap originally started at 1024 lights; because the clustering shader keeps incrementing each cluster's atomic count even after hitting the cap (while clamping writes to avoid out-of-bounds memory access), any overflowing cluster immediately lit up magenta. At 5000 lights, over a third of the screen from the default camera was overflowing, and the diff view exposed whole tiles missing light contributions:

| Lights per cluster, cap 1024 | Diff against every light |
|:---:|:---:|
| ![Clusters over the cap](img/readme/overflow_light_count.png) | ![Missing lights](img/readme/overflow_diff.png) |

Raising the cap to 2048 (sadly doubling the light index buffer size) resolved it completely and brought the diff view back to solid black.

## Performance

All native measurements are from a Release build with vsync off at 1600x900 from the default camera on Vulkan (RTX 3090). Each number is the median of 3 interleaved runs, where each run takes the median of ten 500 ms frame-time windows after 3 s of warmup. The timer covers the entire frame: moving lights, clustering, shading, and the UI overlay.

### Number of lights

![ms per frame by number of lights](img/readme/perf_lights.png)

*ms per frame by number of lights (log scale).*

- **Naive**: scales linearly at roughly 25 ms per 1000 lights (125.3 ms at 5000), since every fragment loops over every light.
- **Forward+**: about 3.3 ms per 1000 lights (17.2 ms at 5000). Without a depth prepass, overdraw makes Forward+ pay for lighting occluded fragments.
- **Clustered deferred**: about 0.7 ms per 1000 lights (4.8 ms at 5000), 3.6x faster than Forward+ at 5000 lights.
- **100 lights**: Forward+ actually wins here, 1.09 ms against 1.32 ms. Deferred always pays the fixed cost of writing and reading back that 28-byte G-buffer regardless of light count, and with very few lights that bandwidth cost outweighs what Forward+ loses to overdraw.

### Cluster grid size

Measured at 5000 lights, with each grid given a per-cluster cap large enough that nothing overflows (5000, 2048, and 1024 from left to right).

![ms per frame by cluster grid](img/readme/perf_grid.png)

*ms per frame by cluster grid (lower is better).*

- **`8 x 4 x 12` (384 clusters)**: large, coarse clusters trap too many lights each, dragging Forward+ up to 27.8 ms.
- **`32 x 16 x 48` (24,576 clusters)**: Forward+ gets faster again (15.6 ms) because each cluster holds fewer lights, while Deferred actually gets *slower* (4.82 ms -> 6.41 ms). Presumably Deferred's lighting pass is already cheap enough at `16 x 8 x 24` that the extra clustering and atomic scatter overhead across 8x as many clusters dominates.

### Cluster depth range

Ending the exponential Z slices at 50 instead of the camera's far plane (1000) spreads all 24 slices across Sponza instead of wasting the back half on empty space. At 5000 lights, Forward+ drops from 17.2 to 15.4 ms (10% faster) and Clustered Deferred drops from 4.8 to 4.6 ms.

### Native and web

Running the same 1600x900 canvas in a release WebAssembly build (read off the on-screen counter, so these are rough; Chromium on Windows runs WebGPU over D3D12):

| Mode | Native, Vulkan | Chromium WebGPU |
|---|---|---|
| Naive, 500 lights | 12.7 ms | about 20 ms |
| Forward+, 5000 lights | 17.2 ms | 22 to 35 ms |
| Clustered deferred, 5000 lights | 4.8 ms | about 13 ms |

Part of that gap is D3D12 itself: running the native build on DX12 at 500 lights in Naive took 16.9 ms against 12.7 ms on Vulkan. My guess for the rest is Chromium's WGSL translation layer and presenting through the browser compositor, though I have not profiled it.

## Usage

Desktop:

```bash
cargo run --release
```

Web, after `cargo install --locked trunk`:

```bash
trunk serve --release --open
```

- **Camera**: hold a mouse button and move the mouse to look around, WASD to move, Q and E to move down and up, Shift to move faster, Alt to move slower.
- **Debug views**: change `debugView` in `shaders/cluster_lighting.wgsl` and rebuild.
- **Timing**: the frame time in the top left is capped by vsync. For measurements, change `AutoVsync` to `AutoNoVsync` in `src/renderer.rs`.

## Credits

- Base code (scene loading, camera, lights, GUI) ported to Rust from [CIS5650-Fall-2026/Project4-WebGPU-Forward-Plus-and-Clustered-Deferred](https://github.com/CIS5650-Fall-2026/Project4-WebGPU-Forward-Plus-and-Clustered-Deferred)
- [Sponza](https://github.com/KhronosGroup/glTF-Sample-Models/tree/main/2.0/Sponza), originally by Crytek, glTF version from Khronos
- [wgpu](https://wgpu.rs/), [winit](https://github.com/rust-windowing/winit), [egui](https://github.com/emilk/egui), [glam](https://github.com/bitshifter/glam-rs), [gltf](https://github.com/gltf-rs/gltf), [bytemuck](https://github.com/Lokathor/bytemuck), [trunk](https://trunkrs.dev/)

## Tools Used

Rust, wgpu, WGSL, WebGPU, WebAssembly, Vulkan, egui, trunk
