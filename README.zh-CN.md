# gfx-ffi

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin)（`>= 0.22.0`）的跨平台动态 `core.ffi` + `std.ffi` **Vulkan 1.3** 与 **OpenGL 3.3 Core / 4.6** 绑定库，内置纯 Lin `VertexLayout`、列主序 `Mat4` 辅助工具以及可释放的 OpenGL 3.3 Core 高层 GPU 对象封装。零编译期 `@Link` 依赖，100% 适配无头 CI 环境。

## 功能特性

- **动态跨平台加载器（`src/loader.lin`）**：
  - 将运行时共享库加载、符号解析与安全句柄释放委托给 [`lin-community/dynload`](https://github.com/lin-community/dynload)（`>=0.1.4`）。
  - 支持 `LIN_VULKAN_LIB` 与 `LIN_OPENGL_LIB` 环境变量覆盖以及各平台标准路径（`libvulkan.1.dylib` / `libMoltenVK.dylib` / `libvulkan.so.1` / `vulkan-1.dll`、OpenGL framework / `libGL.so.1` / `opengl32.dll`）。
  - 在缺少图形驱动时（例如无头 CI）优雅返回 `.Err(GfxError.LibraryNotFound(...))`。
  - 拒绝原生库路径、符号名、着色器源码、uniform 名称以及应用/引擎名称中的内嵌 NUL 字节，返回结构化错误而非截断 C 字符串。
- **Vulkan 1.3（`src/vk_constants.lin`、`src/vk_types.lin`、`src/vk_loader.lin`、`src/vk_device.lin`）**：
  - `VK_MAKE_API_VERSION` 以及 variant/major/minor/patch 解码器（`VK_API_VERSION_1_0`..`1_3`）。
  - 标准 `VkResult`、`VkStructureType`、`VkFormat`、`VkBufferUsageFlags`、`VkShaderStageFlags`、队列/内存/图像/同步/管线标志与 `VkPrimitiveTopology` 常量。
  - 70+ 个动态解析的 Vulkan 1.3 核心符号，覆盖全局、实例、物理设备、逻辑设备、队列、命令池/命令缓冲、缓冲与显存映射、图像与视图、着色器/管线/RenderPass/Framebuffer、Fence/Semaphore 及 `vkCmd*` 录制命令。
  - 带父子引用计数延迟析构与幂等 `Destroy` 的 RAII 托管句柄：`VkEntry`、`VkInstance`、`VkDevice`、`VkCommandPool`、`VkBuffer`、`VkDeviceMemory`、`VkImage`、`VkImageView`、`VkShaderModule`、`VkPipelineLayout`、`VkRenderPass`、`VkFramebuffer`、`VkPipeline`、`VkFence`、`VkSemaphore`。
- **OpenGL 3.3 Core / 4.6（`src/gl_constants.lin`、`src/gl_loader.lin`、`src/gl_api.lin`、`src/gl_api_ext.lin`、`src/gl_objects.lin`、`src/gl_mesh.lin`、`src/gl_texture_fbo.lin`、`src/geometry.lin`）**：
  - 标准 OpenGL 常量（缓冲、着色器、纹理、深度格式、剔除、混合、帧缓冲、错误与状态字符串格式化）。
  - `GlLoader` 同时支持系统库符号与用户提供的 `getProcAddress` 回调，并新增 `liveObjects` 引用计数，在所有 `*WithLoader` GPU 对象销毁前禁止提前 `dynload.Close`。
  - `GlApi` 安全封装覆盖缓冲、子数据更新、VAO、着色器、InfoLog（上限 65536 字节）、程序、uniform、纹理、mipmap、FBO、渲染状态开关、绘制调用、视口、清屏与错误检查。
  - 高层 GPU 对象与声明式渲染状态机：`GlCullMode`、`GlBlendMode`、`GlRenderState`（`Default`、`Opaque3D`、`TransparentAlpha`、`UiOverlay`、`Apply`）、`GlShaderProgram`（带 uniform 位置缓存与编译/链接失败零泄漏回滚）、`GlMesh`（`VAO`/`VBO`/可选 `EBO`）、`GlTexture2D`（`RGBA8888` / `Depth`）与 `GlFramebuffer`（离屏颜色与仅深度阴影贴图，含完整性校验）。
  - 纯 Lin `VertexLayout` 步幅/偏移构建器与右手系列主序 `Mat4` 矩阵数学（`z in [-1, 1]`）。

## 环境要求

- **Lin**：`>= 0.22.0`
- **依赖**：`"lin-community/dynload" = ">=0.1.4"`

## 安装

在 `lin.toml` 中使用下划线别名引入 `gfx-ffi`：

```toml
[dependencies]
gfx_ffi = { pkg = "lin-community/gfx-ffi", version = "0.2.1" }
```

## 快速开始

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

## 性能基线（Performance Baselines）

最新参考中位数（`aarch64-macos`）：`Mat4Mul` `72.3 ns`、`VertexLayoutBuild` `1.1 us`、`VkApiVersionFormat` `119.4 ns`、`GlRenderStateApplyMock` `397.2 ns`、`GlShaderUniformCacheMock` `114.4 ns`。

历史单队列串行基线（`lin bench 0.21.3` | `aarch64-macos` | `samples=5`, `warmup=50ms`, `time=200ms`）：

| 基准函数 | 0.1.5 基线 | 0.2.0 中位数 | Allocs / op | 说明 |
| :--- | :---: | :---: | :---: | :--- |
| `BenchMat4Mul` | 74.1 ns | 66.4 ns (±2.3%) | 0 B / 0 | 既有基准 |
| `BenchVertexLayoutBuild` | 6.9 µs | 6.4 µs (±1.2%) | 879 B / 9 | 既有基准 |
| `BenchVkApiVersionFormat` | 4.8 µs | 4.5 µs (±0.4%) | 256 B / 10 | 既有基准 |
| `BenchGlRenderStateApplyMock` | — | 2.1 µs (±0.5%) | 0 B / 0 | 0.2.0 新增 Mock 状态机切换 |
| `BenchGlShaderUniformCacheMock` | — | 328.8 ns (±0.9%) | 0 B / 0 | 0.2.0 新增 uniform 缓存命中稳态路径 |

## 已知限制（Known Limitations）

1. **GL 上下文线程归属**：OpenGL 3.3 Core 对象操作必须发生在持有当前 GL 上下文的线程；跨线程共享仅限只读数学/布局/状态值（`Mat4`、`VertexLayout`、`GlRenderState`）。
2. **Vulkan WSI 扩展**：已覆盖核心 Vulkan 1.3 实例、物理/逻辑设备、命令缓冲、显存、资源、管线与同步对象；平台窗口表面与交换链（`VK_KHR_surface` / `VK_KHR_swapchain`）可通过 `GetInstanceProcAddr` / `GetDeviceProcAddr` 扩展解析。
3. **非纯 Lin（`(ffi)`）包**：真实 GPU 调用依赖原生动态库（`--bare` / `wasm32` / `js` 仅可使用纯数学/布局工具与 Mock）。
4. **单次 `glGetError()` 检查**：`api.CheckError` 每次读取一个 `glGetError()` 错误码；若外部代码遗留脏状态，需在建资源前手动清空。

## 许可证

Apache-2.0。详见 [LICENSE](LICENSE)。
