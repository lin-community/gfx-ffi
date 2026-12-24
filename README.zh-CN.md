# gfx-ffi

面向 Lin 的跨平台动态 `core.ffi` + `std.ffi` **Vulkan 1.3** 与 **OpenGL 4.6** 绑定库，附带纯 Lin `VertexLayout` 与列主序 `Mat4` 辅助工具。零编译期 `@Link` 依赖，100% 适配无头 CI 环境。

## 功能特性

- **动态跨平台加载器（`src/loader.lin`）**：
  - 将运行时共享库加载、符号解析与安全句柄释放委托给 [`lin-community/dynload`](https://github.com/lin-community/dynload)，底层基于 `core.ffi` C ABI 类型与 `std.ffi` NUL 结尾字符串辅助函数。
  - 支持 `LIN_VULKAN_LIB` 与 `LIN_OPENGL_LIB` 环境变量覆盖以及各平台标准路径（`libvulkan.1.dylib` / `libMoltenVK.dylib` / `libvulkan.so.1` / `vulkan-1.dll`、OpenGL framework / `libGL.so.1` / `opengl32.dll`）。
  - 在缺少图形驱动时（例如无头 CI）优雅返回 `.Err(GfxError.LibraryNotFound(...))`。
  - 拒绝原生库路径、符号名、着色器源码、uniform 名称以及应用/引擎名称中的内嵌 NUL 字节，返回结构化错误而非截断 C 字符串。
- **Vulkan 1.3（`src/vk_constants.lin`、`src/vk_types.lin`、`src/vk_loader.lin`）**：
  - `VK_MAKE_API_VERSION` 以及 variant/major/minor/patch 解码器（`VK_API_VERSION_1_0`..`1_3`）。
  - 标准 `VkResult`、`VkStructureType`、`VkFormat`、`VkBufferUsageFlags`、`VkShaderStageFlags` 与 `VkPrimitiveTopology` 常量。
  - `@ReprC` C ABI 结构体：`VkApplicationInfo`、`VkInstanceCreateInfo`、`VkBufferCreateInfo`、`VkViewport`、`VkRect2D`、`VkOffset2D`、`VkExtent2D`、`VkExtent3D`、`VkClearColorValue`、`VkSubmitInfo`。
  - 动态 `VkEntry` 加载器（`vkGetInstanceProcAddr`、`vkEnumerateInstanceVersion`、`vkCreateInstance`、`vkDestroyInstance`、`vkEnumeratePhysicalDevices`）。
  - 安全的生命周期所有权管理：`VkEntry.Close()` 会立即失效所有入口副本，并在仍有活动 `VkInstance` 句柄时延迟卸载共享库；`VkInstance.Destroy()` 在副本间幂等，且卸载后绝不会调用悬空销毁指针。
- **OpenGL 4.6（`src/gl_constants.lin`、`src/gl_loader.lin`、`src/gl_api.lin`、`src/geometry.lin`）**：
  - 标准 OpenGL 常量（缓冲、着色器、纹理、图元、清屏掩码、错误码）。
  - `GlLoader` 同时支持系统库符号与用户提供的 `getProcAddress` 回调（例如来自 GLFW 或 SDL3）。
  - `GlApi` 封装缓冲、VAO、着色器、程序、uniform、纹理、绘制调用、视口、清屏与错误检查。
  - 纯 Lin `VertexLayout` 步幅/偏移构建器与列主序 `Mat4` 矩阵数学。

## 使用示例

```lin
import gfx_ffi

pub fun Main() {
	// Vulkan 1.3 动态加载器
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

	// 纯 Lin 顶点布局与变换矩阵
	let layout = gfx_ffi.VertexLayout.New()
		.Push(0u32, "aPos", .Vec3)
		.Push(1u32, "aUv", .Vec2)
	let mvp = gfx_ffi.Mat4.Translation(0.0 as F32, 1.0 as F32, -5.0 as F32)
	Println("Vertex stride: " + layout.Stride().ToString())
	_ = mvp
}
```

## 许可证

Apache-2.0。详见 [LICENSE](LICENSE)。
