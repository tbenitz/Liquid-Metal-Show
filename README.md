# MERCURY — Liquid Metal Dreams

An endless exhibition of **110 three-dimensional sculptures**. Mercury gathers into a concept car, falls back into the pool, then rises as a winged dragon. After the opening, the show alternates between pool sequences and direct morphs.

[Download the standalone HTML](https://github.com/tbenitz/Liquid-Metal-Show/raw/refs/heads/main/index.html) and open it in Chrome. The approximately 13 MB file includes the renderer, geometry and shaders. No installation, backend, key or model download is needed. It also works on a static host such as GitHub Pages.

## Watch and direct

Move the pointer or tap the scene to reveal the controls. Drag to orbit and scroll to zoom.

| Key | Action |
| --- | --- |
| Space | Pause or resume |
| Left / right | Previous or next sculpture |
| C | Collection and imports |
| S | Settings |
| H | Hide controls |
| F | Fullscreen |
| Escape | Close panel or leave fullscreen |

**Collection** generates its previews from the actual meshes. Search, filter, mark favorites, queue a sculpture or make a playlist. The checkmark includes an item in playback. The multiplier changes its probability when shuffling.

**Settings** includes 15 materials, 10 procedural environments, nine art presets, camera choices and four quality levels. Under Timing, choose Vary to randomize a duration between two values. Under Flow, set the frequency of each formation or dissolution and the chance of a direct morph. Set a style weight to zero to disable it.

**Sound** uses local Web Audio analysis for a music file or microphone. Ambient sound is optional. **Capture** saves a PNG or, when supported, records WebM clips. Clip data stays in memory until recording stops. Use shorter clips on low-memory machines.

## Local files and storage

Import an OBJ, STL, GLB or embedded glTF with uncompressed triangle geometry. Use Y-up orientation. Materials and rig animation are replaced with the show's own surfaces and motion. Images produce a relief from pixel brightness. Imported geometry is saved in IndexedDB where available. Settings and playlists use local storage. Storage is specific to the browser and site, and opening a local file can have different storage behavior from a hosted page.

## Rendering notes

WebGL 2 is required. The default Balanced mode uses 36,000 moving samples and adaptive resolution. Choose Efficiency to reduce the sample count and skip the extra smoothing passes. Higher modes reach 142,000 samples. WebGPU compute accelerates triangle-area sampling if available, with a CPU fallback for preparation. WebGL shaders handle particle motion and surface rendering in both cases.

The liquid is a visual approximation. It uses projected droplet depth, bilateral smoothing, reconstructed normals, mirrored geometry, procedural lighting and a continuous triangle mesh as the shape settles. The pool and distant scenery are shader effects. The glass look samples the environment. This is an artistic rendering system with approximate surface correspondence, without a volume-conserving fluid solver or path-traced refraction. During direct morphs, spatially sorted surface samples travel between the two meshes. Some interruptions accelerate the current phase before taking the new route.

The collection includes 79 Poly Haven works, five Khronos sample assets and 26 additional meshes including a Utah teapot and original parametric sculptures. See [credits and licenses](CREDITS.md). The app also includes credits in Settings.
