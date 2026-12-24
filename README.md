# gfx-ffi

Cross-platform dynamic `core.ffi` + `std.ffi` bindings for **Vulkan 1.3** and **OpenGL 4.6** in Lin, with pure-Lin `VertexLayout` and column-major `Mat4` helpers. Zero compile-time `@Link` dependencies; 100% headless CI-safe.

## Features

- **Dynamic Cross-Platform Loader (`src/loader.lin`)**:
  - Delegates runtime shared-library loading, symbol resolution, and safe handle closing to [`lin-community/dynload`](https://github.com/lin-community/dynload) (`>=0.1.2` as of `0.1.3`), built on `core.ffi` C ABI types and `std.ffi` NUL-terminated string helpers.
  - Supports `LIN_VULKAN_LIB` and `LIN_OPENGL_LIB` environment overrides as well as standard platform paths (`libvulkan.1.dylib` / `libMoltenVK.dylib` / `libvulkan.so.1` / `vulkan-1.dll`, OpenGL framework / `libGL.so.1` / `opengl32.dll`).
  - Gracefully returns `.Err(GfxError.LibraryNotFound(...))` when graphics drivers are absent (e.g. headless CI).
  - Rejects interior NUL bytes in native library paths, symbol names, shader sources, uniform names, and application/engine names with structured errors instead of truncating C strings.
- **Vulkan 1.3 (`src/vk_constants.lin`, `src/vk_types.lin`, `src/vk_loader.lin`)**:
  - `VK_MAKE_API_VERSION` and variant/major/minor/patch decoders (`VK_API_VERSION_1_0`..`1_3`).
  - Canonical `VkResult`, `VkStructureType`, `VkFormat`, `VkBufferUsageFlags`, `VkShaderStageFlags`, and `VkPrimitiveTopology` constants.
  - `@ReprC` C ABI structs: `VkApplicationInfo`, `VkInstanceCreateInfo`, `VkBufferCreateInfo`, `VkViewport`, `VkRect2D`, `VkOffset2D`, `VkExtent2D`, `VkExtent3D`, `VkClearColorValue`, `VkSubmitInfo`.
  - Dynamic `VkEntry` loader (`vkGetInstanceProcAddr`, `vkEnumerateInstanceVersion`, `vkCreateInstance`, `vkDestroyInstance`, `vkEnumeratePhysicalDevices`).
  - Safe lifecycle ownership: `VkEntry.Close()` invalidates all entry copies immediately and defers shared-library unload while live `VkInstance` handles remain; `VkInstance.Destroy()` is idempotent across copies and never calls a stale destroy pointer after unload.
- **OpenGL 4.6 (`src/gl_constants.lin`, `src/gl_loader.lin`, `src/gl_api.lin`, `src/geometry.lin`)**:
  - Canonical OpenGL constants (buffers, shaders, textures, primitives, clear masks, error codes).
  - `GlLoader` supporting both OS library symbols and user-supplied `getProcAddress` callbacks (e.g. from GLFW or SDL3).
  - `GlApi` wrappers for buffers, VAOs, shaders, programs, uniforms, textures, draw calls, viewport, clear, and error checks.
  - Pure-Lin `VertexLayout` stride/offset builder and column-major `Mat4` matrix math.

## Usage

```lin
import gfx_ffi

pub fun Main() {
	// Vulkan 1.3 dynamic loader
	match gfx_ffi.VkEntry.Load() {
		.Ok(entry) => {
			var vk = entry
			defer { vk.Close() }
			if let .Ok(ver) = vk.EnumerateInstanceVersion() {
				Println("Vulkan " + gfx_ffi.VkFormatApiVersion(ver))
			}
		}
		.Err(e) => Println("Vulkan unavailable: " + e.ToString())
	}

	// Pure-Lin vertex layout & transform matrix
	let layout = gfx_ffi.VertexLayout.New()
		.Push(0u32, "aPos", .Vec3)
		.Push(1u32, "aUv", .Vec2)
	let mvp = gfx_ffi.Mat4.Translation(0.0 as F32, 1.0 as F32, -5.0 as F32)
	Println("Vertex stride: " + layout.Stride().ToString())
	_ = mvp
}
```

## License

Apache-2.0. See [LICENSE](LICENSE).
