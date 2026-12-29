# gfx-ffi

English | [简体中文](README.zh-CN.md)

Cross-platform dynamic `core.ffi` + `std.ffi` bindings for **Vulkan 1.3** and **OpenGL 3.3 Core / 4.6** in [Lin](https://github.com/linlang-dev/lin) (`>= 0.22.0`), with pure-Lin `VertexLayout`, column-major `Mat4` helpers, and managed OpenGL 3.3 Core GPU objects. Zero compile-time `@Link` dependencies; 100% headless CI-safe.

## Features

- **Dynamic Cross-Platform Loader (`src/loader.lin`)**:
  - Delegates runtime shared-library loading, symbol resolution, and safe handle closing to [`lin-community/dynload`](https://github.com/lin-community/dynload) (`>=0.1.4`).
  - Supports `LIN_VULKAN_LIB` and `LIN_OPENGL_LIB` environment overrides as well as standard platform paths (`libvulkan.1.dylib` / `libMoltenVK.dylib` / `libvulkan.so.1` / `vulkan-1.dll`, OpenGL framework / `libGL.so.1` / `opengl32.dll`).
  - Gracefully returns `.Err(GfxError.LibraryNotFound(...))` when graphics drivers are absent (e.g. headless CI).
  - Rejects interior NUL bytes in native library paths, symbol names, shader sources, uniform names, and application/engine names with structured errors instead of truncating C strings.
- **Vulkan 1.3 (`src/vk_constants.lin`, `src/vk_types.lin`, `src/vk_loader.lin`, `src/vk_device.lin`)**:
  - `VK_MAKE_API_VERSION` and variant/major/minor/patch decoders (`VK_API_VERSION_1_0`..`1_3`).
  - Canonical `VkResult`, `VkStructureType`, `VkFormat`, `VkBufferUsageFlags`, `VkShaderStageFlags`, queue/memory/image/sync/pipeline flags, and `VkPrimitiveTopology` constants.
  - 70+ dynamic Vulkan 1.3 global, instance, physical-device, logical-device, queue, command-pool/buffer, buffer/memory, image/image-view, shader/pipeline/render-pass/framebuffer, fence/semaphore, and `vkCmd*` bindings resolved through `vkGetInstanceProcAddr` and `vkGetDeviceProcAddr`.
  - Managed RAII Vulkan handles (`VkEntry`, `VkInstance`, `VkDevice`, `VkCommandPool`, `VkBuffer`, `VkDeviceMemory`, `VkImage`, `VkImageView`, `VkShaderModule`, `VkPipelineLayout`, `VkRenderPass`, `VkFramebuffer`, `VkPipeline`, `VkFence`, `VkSemaphore`) with parent-child deferred teardown and idempotent `Destroy`.
- **OpenGL 3.3 Core / 4.6 (`src/gl_constants.lin`, `src/gl_loader.lin`, `src/gl_api.lin`, `src/gl_api_ext.lin`, `src/gl_objects.lin`, `src/gl_mesh.lin`, `src/gl_texture_fbo.lin`, `src/geometry.lin`)**:
  - Canonical OpenGL constants (buffers, shaders, textures, depth formats, culling, blending, framebuffers, error/status formatters).
  - `GlLoader` supporting both OS library symbols and user-supplied `getProcAddress` callbacks, with `liveObjects` refcount deferring `dynload.Close` until all `*WithLoader` GPU objects are destroyed.
  - `GlApi` safe wrappers covering buffers, sub-data, VAOs, shaders, info logs (capped at 65536 bytes), programs, uniforms, textures, mipmaps, framebuffers, state toggles, draw calls, viewport, clear, and error checks.
  - Managed GPU objects and render state machine: `GlCullMode`, `GlBlendMode`, `GlRenderState` (`Default`, `Opaque3D`, `TransparentAlpha`, `UiOverlay`, `Apply`), `GlShaderProgram` (with uniform location cache and zero-leak compile/link rollback), `GlMesh` (`VAO`/`VBO`/optional `EBO`), `GlTexture2D` (`RGBA8888` / `Depth`), and `GlFramebuffer` (offscreen color and depth-only shadow maps with completeness validation).
  - Pure-Lin `VertexLayout` stride/offset builder and right-handed column-major `Mat4` matrix math (`z in [-1, 1]`).

## Requirements

- **Lin**: `>= 0.22.0`
- **Dependency**: `"lin-community/dynload" = ">=0.1.4"`

## Installation

Add `gfx-ffi` to `lin.toml` using the underscore alias:

```toml
[dependencies]
gfx_ffi = { pkg = "lin-community/gfx-ffi", version = "0.2.1" }
```

## Quick Start

```lin
import gfx_ffi

pub fun RenderFrame(loader: gfx_ffi.GlLoader, api: gfx_ffi.GlApi, vsSrc: String, fsSrc: String) -> Unit ! gfx_ffi.GfxError {
	var shader = try gfx_ffi.GlShaderProgram.CompileWithLoader(loader, api, vsSrc, fsSrc)
	defer { shader.Destroy() }

	let state = gfx_ffi.GlRenderState.Opaque3D()
	try state.Apply(api)

	let proj = gfx_ffi.Mat4.Perspective(1.04719755, 16.0 as F32 / 9.0 as F32, 0.1 as F32, 100.0 as F32)
	try shader.Use()
	try shader.SetMat4("uMvp", proj)
	.Ok(.())
}
```

## Performance Baselines

Latest recorded medians (`aarch64-macos`): `Mat4Mul` `72.3 ns`, `VertexLayoutBuild` `1.1 us`, `VkApiVersionFormat` `119.4 ns`, `GlRenderStateApplyMock` `397.2 ns`, `GlShaderUniformCacheMock` `114.4 ns`.

Historical serial baseline (`lin bench 0.21.3` | `aarch64-macos` | `samples=5`, `warmup=50ms`, `time=200ms`):

| Benchmark | 0.1.5 Baseline | 0.2.0 Median | Allocs / op | Notes |
| :--- | :---: | :---: | :---: | :--- |
| `BenchMat4Mul` | 74.1 ns | 66.4 ns (±2.3%) | 0 B / 0 | Existing baseline |
| `BenchVertexLayoutBuild` | 6.9 µs | 6.4 µs (±1.2%) | 879 B / 9 | Existing baseline |
| `BenchVkApiVersionFormat` | 4.8 µs | 4.5 µs (±0.4%) | 256 B / 10 | Existing baseline |
| `BenchGlRenderStateApplyMock` | — | 2.1 µs (±0.5%) | 0 B / 0 | New 0.2.0 mock state apply |
| `BenchGlShaderUniformCacheMock` | — | 328.8 ns (±0.9%) | 0 B / 0 | New 0.2.0 steady-state uniform cache hit |

## Known Limitations

1. **GL context thread affinity**: OpenGL 3.3 Core object operations must run on the thread holding the current GL context; only read-only math/layout/state values (`Mat4`, `VertexLayout`, `GlRenderState`) are safe to share across threads.
2. **Vulkan swapchain/WSI extensions**: Core Vulkan 1.3 instance, physical-device, logical-device, command buffer, memory, resource, pipeline, and sync handles are covered; platform surface/swapchain (`VK_KHR_surface` / `VK_KHR_swapchain`) bindings remain extension-level via `GetInstanceProcAddr` / `GetDeviceProcAddr`.
3. **Non-pure `(ffi)` package**: Real GPU calls require native dynamic libraries (`--bare` / `wasm32` / `js` can only use pure math/layout helpers and mocks).
4. **Single `glGetError()` check**: `api.CheckError` reads one `glGetError()` value per call; clear stale GL errors left by external code before creating objects.

## License

Apache-2.0. See [LICENSE](LICENSE).
