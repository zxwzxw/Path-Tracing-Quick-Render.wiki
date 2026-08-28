# Path Tracing Quick Render 1.3.0 中文使用指南

## 1. 适用范围

本插件用于 Unreal Engine 5.6、5.7、5.8 的 Win64 Editor，在编辑器中完成单帧 Path Tracing 预览、快速截图和 Movie Render Queue 最终 PNG 输出。

插件是 Editor 模块，不用于打包后的游戏运行时。

## 2. 安装

1. 关闭 Unreal Editor。
2. 根据项目引擎选择 `UE5.6`、`UE5.7` 或 `UE5.8` 包。
3. 将插件放到：

   ```text
   <Project>/Plugins/PathTracingQuickRender/
   ```

4. 确认目录中直接包含：

   ```text
   PathTracingQuickRender.uplugin
   Binaries/
   Source/
   ```

5. 启动项目，在 **编辑 → 插件** 中确认插件已启用。
6. 如果提示模块针对其他引擎构建，说明选错版本；不要让 UE 5.6 加载 UE 5.7/5.8 的 DLL。

## 3. 环境要求

- Windows 10/11。
- 支持 DXR 的 NVIDIA、AMD 或 Intel 显卡与兼容驱动。
- 项目运行在 DirectX 12。
- Hardware Ray Tracing、Path Tracing 和 Skin Cache Shader Support 已启用。
- Movie Render Pipeline 插件可用。
- 当前关卡已保存；World Partition 外部 Actor 也必须保存。

打开面板后，“环境与目标”中的项目、运行时 PT 和 RHI 应全部正常。若项目设置未开启，点击 **一键配置项目**，保存并重启编辑器。

## 4. 打开面板

在主菜单选择：

```text
窗口 → Path Tracing 快速渲染
```

顶部可在 `EN`、`中文`、`日本語` 之间切换。语言与常用设置保存在本机 Editor 配置中。

面板中间是可滚动、可折叠的 UE5 暗色分类；底部状态、进度和取消按钮固定显示。

## 5. 首次使用流程

1. 在关卡视口中调整最终构图。
2. 在“环境与目标”确认 GPU、显存、内存、活动透视视口和相机来源。
3. 展开“视口预览”，点击 **启用 PATH TRACING**。
4. 先选择“草稿”或“预览”，等待画面收敛并检查灯光、材质和曝光。
5. 在“输出”选择分辨率。
6. 点击“智能安全”中的 **应用安全推荐**。
7. 需要预览记录时使用快速截图；需要可重复的满采样结果时使用最终渲染。

## 6. 质量预设

| 预设 | SPP | 最大反弹 | 用途 |
| --- | ---: | ---: | --- |
| 草稿 | 64 | 4 | 构图、材质快速检查 |
| 预览 | 256 | 8 | 日常灯光预览 |
| 平衡 | 512 | 12 | 常规成片起点 |
| 智能最终 | 自动 | 自动 | 根据显存、内存和分辨率推荐 |

高级参数中的数值采用统一属性列布局：

- **采样数 SPP**：MRQ Spatial Sample Count，Temporal 固定为 1。
- **最大反弹**：光线路径最大反弹次数。
- **滤波宽度**：Path Tracer 重建滤波宽度。
- **最大路径强度**：限制极亮路径；`-1` 表示不限制。
- **降噪**：累积完成后执行降噪。
- **可见光源**：允许光源几何体被相机光线看到。
- **自发光照明**：允许 Emissive 材质贡献照明。
- **参考大气**：使用精度更高、成本更大的参考大气模型。

## 7. 快速截图

快速截图复用编辑视口当前累积结果，适合构图确认和临时交付。

推荐设置：

1. 保持“使用视口分辨率”开启。
2. 设定 2 至 10 秒等待时间，让 Path Tracing 继续累积。
3. 点击 **快速截图**。

输出目录：

```text
<Project>/Saved/Screenshots/WindowsEditor/
```

这是 Win64 Editor 当前使用的目录；UE 的平台目录名可能随运行目标变化。插件会把该路径转换为规范化绝对路径后再创建、显示和打开目录。插件会等待 PNG 真正写入磁盘，并恢复编辑器原有的高分辨率截图裁切、蒙版、HDR 和文件名状态。

## 8. 最终渲染

最终渲染使用临时 Level Sequence、临时 MRQ Queue 和 PIE Executor，只输出一帧 PNG。

1. 选择输出分辨率。
2. 决定使用当前视口相机，或在 Outliner 中选择 Camera Actor 后开启“使用选中的 Camera Actor”。
3. 选择质量预设或调整高级参数。
4. 保持智能分块开启。
5. 点击 **开始最终渲染**。
6. 根据提示保存当前地图。
7. 在底部查看进度；需要中止时点击取消。

输出目录：

```text
<Project>/Saved/MovieRenders/PathTracingQuickRender/
```

插件使用时间戳、随机 ID 和帧号生成唯一文件名，不覆盖旧图，也不修改用户自己的 MRQ Queue。

## 9. 4K 与分块曝光

4K 通常自动使用 2×2 分块。分块可以降低单次 Render Target 和 GPU Dispatch 压力，但 UE 的自动曝光需要 tile history。

1.3.0 会在分块时：

- 分配每块自动曝光历史。
- 将持久 GPU 历史分页到系统内存。
- 保留 10% tile overlap。
- 限制 `TileCount² × SPP` 的单 Tick 批量规模。

这会比完全关闭历史多使用一些系统内存，也可能稍慢，但可以避免 `Camera Auto Exposure Method not supported` 警告和最终 PNG 全黑。

不要为了减少少量内存手动关闭插件配置中的历史机制。内存不足时应降低分辨率/SPP，或使用安全推荐。

## 10. 智能安全与专家模式

插件每 2 秒读取 DXGI 显存预算和系统可用内存，并在最终渲染前再次检查。

以下情况会硬性阻止渲染：

- 无法读取显存预算。
- 显存安全余量不足。
- 系统可用内存少于 6 GB。
- 分辨率、SPP、反弹或分块超过绝对上限。

专家模式只能绕过“工作量过高”，不能绕过资源不足。高风险任务仍需要二次确认。

## 11. 渲染后的资源释放

最终渲染开始时，插件暂停编辑视口 Path Tracing。结束、失败或取消后会：

- 保持视口为 Lit，避免立刻重新占用 GPU。
- 恢复 OIT 和本次 MRQ 临时 CVar。
- 解绑 Executor 委托。
- 释放临时 Sequence、Queue、Job 和 Executor。
- 请求完整 Unreal GC。

UE 仍可能保留 Shader、PSO、纹理和 D3D12 资源池缓存。若占用稳定而不随每次渲染持续增长，通常属于引擎缓存；若每次渲染后持续阶梯式增长，再使用 `memreport`、RHI 内存统计和 Unreal Insights 排查。

## 12. 常见问题

### 最终渲染按钮不可用

检查环境、透视视口、地图保存状态、显存/内存余量，以及是否有其他 MRQ 或截图任务运行。

### 4K 图片全黑

确认使用对应引擎的 1.3.0 包。旧 DLL 可能仍包含关闭 tile history 的逻辑。关闭编辑器后重新安装正确版本，必要时删除插件旧 `Binaries` 和 `Intermediate`。

### 自动曝光警告重复刷屏

确认没有混用旧源码和旧 DLL。当前版本的分块配置会建立自动曝光历史；如果仍出现警告，检查是否有其他 MRQ Preset 或插件覆盖 High Resolution Setting。

### 输出相机不正确

关闭“使用选中的 Camera Actor”会复制当前透视视口；开启后必须选中 `CameraActor` 或 `CineCameraActor`。

### 地图未保存

新地图必须先保存到 `/Game`；World Partition 外部 Actor 的修改也必须写入磁盘。

### 渲染后显存没有立即清零

插件对象已经释放，但 UE/D3D12 会保留缓存。观察多次相同渲染后的稳定值，而不是只比较单次峰值和空闲值。

### InstancedFoliageActor 中的草或树消失

不要只检查 `MinLOD=0`。先确认 CVar 在编辑器启动前生效，再检查组件的 Visible in Ray Tracing、实例裁剪、WPO 和 Nanite fallback/native 模式。完整步骤见第 14 节。

### 第一次渲染长时间无响应

首次使用复杂场景可能同时编译大量 Shader/RTPSO，并建立 Nanite、Groom 或 WPO 光追加速结构。先取消高质量任务，用草稿档和较低分辨率完成一次预热，等待 Shader 编译结束后再开始最终渲染。

## 13. 渲染前检查清单与安全边界

开始最终渲染前建议确认：

1. 当前地图和 World Partition 外部 Actor 已保存。
2. 使用草稿/预览档确认相机、曝光、材质和特殊内容可见。
3. Shader 编译状态已稳定，Output Log 没有持续出现新的编译任务。
4. 关闭其他占用大量 GPU、显存或系统内存的程序。
5. 智能安全不是红色阻止状态；高成本任务优先应用安全推荐。
6. 4K 或更高分辨率保持智能分块开启。
7. 第一次测试不要同时使用高分辨率、高 SPP、高反弹、Groom 和大量 WPO 实例。

智能安全主要根据 DXGI 显存预算、当前显存占用、系统内存、分辨率、SPP、反弹、降噪和分块评估风险。它无法提前精确知道一个场景需要编译多少 Shader，也无法完全预测动态 BLAS、驱动或第三方插件成本。如果游戏线程/渲染线程已经被一次超长同步工作阻塞，看门狗也可能无法立即获得调度，因此安全推荐不能替代逐级测试。

建议逐级验证：

```text
1080p + 草稿 → 1080p + 预览 → 目标分辨率 + 安全推荐 → 需要时再逐步增加 SPP
```

## 14. Nanite、InstancedFoliageActor 与特殊内容

### 14.1 InstancedFoliageActor 是否支持

支持。`InstancedFoliageActor` 中的植被通常由 `FoliageInstancedStaticMeshComponent` / HISM 组件渲染，而 UE Path Tracer 支持 ISM 和 HISM。对象消失通常来自组件可见性、实例裁剪、WPO 或 Nanite 表示，不是 Actor 类型本身不受支持。

按以下顺序检查：

1. 选中对应 Foliage/组件，确认 **Visible in Ray Tracing** 开启。
2. 如果使用风动，确认 **Evaluate World Position Offset** 和 **Evaluate World Position Offset in Ray Tracing** 开启。
3. 蒙版 Nanite 植被可以检查高级属性 **Force Nanite for Masked**；它只影响是否强制使用 Nanite 蒙版路径，不能修复已经过度简化的 Fallback Mesh。
4. 确认植被没有被 Foliage Type、组件或 Cull Distance 设置提前剔除。
5. 在 Output Log 中确认启动后的实际 CVar 值，而不是只确认控制台历史中曾经输入过命令。

### 14.2 项目启动配置

关闭 Unreal Editor，在 `<Project>/Config/DefaultEngine.ini` 的现有 `[SystemSettings]` 段中合并：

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

如果已有 `[SystemSettings]`，只追加键值，不要重复创建同名段。保存后完整重启编辑器。

`r.RayTracing.Nanite.Mode=1` 使用实验性的原生 Nanite 光追表示，应作为启动级设置。不要在复杂地图已经加载、光追几何已经注册后反复从 0 热切换到 1；本项目的 UE 5.6.1 验证曾由此触发 Renderer 断言。实例裁剪、WPO 等普通 CVar 可以按需调整，但仍应在最终渲染前用低质量任务验证。

`EvaluateWPO=-1` 表示只对组件自身允许 WPO 的实例启用光追 WPO。大量草、树叶或其他实例启用 WPO 会增加动态 BLAS 构建和显存压力；如果只需要静态最终图，可先用 `0` 对照是否为 WPO 路径导致的问题。

### 14.3 为什么 Nanite 模型看起来被减面

Path Tracer 默认使用 Nanite Fallback Mesh，而不是光栅视口中的完整 Nanite 表示。`MinLOD=0` 只控制传统实例 LOD，不能恢复 Fallback 构建阶段已经丢失的三角形。

可选方案：

- 使用启动级 `r.RayTracing.Nanite.Mode=1`，让 Path Tracer 使用实验性原生 Nanite 光追表示。
- 如果不能使用原生模式，只能在 Static Mesh 中降低 Fallback Relative Error 或提高 Fallback Triangle Percent；这会修改模型资产并增加内存。
- 对细草卡、叶片和极小缩放实例，Fallback Relative Error 过高可能使有效几何几乎消失。

插件不会自动重建或修改模型的 Fallback Mesh，也不会改写材质。

### 14.4 特殊内容注意事项

| 内容 | 状态与处理 |
| --- | --- |
| HDRI Backdrop | 不适合直接用于 Path Tracer；使用带纹理的 Sky Light。 |
| Water Geometry | 需要 `r.RayTracing.Geometry.Water 1`；材质表现仍应逐场景验证。 |
| Groom / Hair | 支持但资源开销高，部分路径仍属实验性；大量毛发可导致加速结构构建超时或内存不足。 |
| Volumetric Cloud | UE 5.6 起支持；更精确的多重散射会显著增加耗时。 |
| Volumetric Fog | 使用启用 Volumetric Fog 的 Exponential Height Fog；并非所有非物理参数都有等价表现。 |
| Niagara / 骨骼动画 / 动态 WPO | 视口累积期间可能拖影或模糊；最终输出使用 MRQ。 |
| Substrate | 有初步支持，但属于持续开发中的渲染路径；逐材质验证。 |
| Heterogeneous Volumes / Sparse Volume Texture | 部分或初步支持，资源成本高。 |
| Decal | UE Path Tracer 支持 Decal Actor 和 Mesh Decal；仍需检查材质路径。 |
| Cable、第三方自定义组件 | 取决于组件是否向 Ray Tracing Scene 提交有效几何；插件不能替第三方组件补充渲染代理。 |

Epic 的支持列表不是所有引擎功能的完整清单。跨 UE 5.6、5.7、5.8 发布时，应在目标引擎包内分别验证场景，而不是只在一个版本验证源码可以编译。

## 15. 输出日志与诊断

遇到失败时，优先保存以下信息：

- `Window → Developer Tools → Output Log` 中从点击按钮到失败结束的完整日志。
- 当前引擎完整版本号、GPU 型号和驱动版本。
- 输出分辨率、SPP、反弹、分块和降噪状态。
- 智能安全区显示的预算显存、已用显存、可用显存和系统内存。
- 问题对象类型、Static Mesh、材质、Nanite、WPO、Visible in Ray Tracing 状态。
- `<Project>/Saved/Logs/` 下本次编辑器日志。

诊断实例和光追几何成本时可使用 UE 的 GPU/光追分析命令，例如 `D3D12.DumpRayTracingGeometries`。这些命令可能输出大量日志，建议只在复现场景中短时使用。

## 16. 文档与验证范围

- 本指南描述当前 1.3.0 本地源码已实现的功能。
- [VALIDATION_REPORT_1.3.0.md](VALIDATION_REPORT_1.3.0.md) 记录编译和自动化验证范围。
- [TEST_REPORT.md](TEST_REPORT.md) 是历史 1.2.0 报告，不应覆盖当前行为。
- 兼容性说明参考 Epic 的 [Path Tracer](https://dev.epicgames.com/documentation/en-us/unreal-engine/path-tracer-in-unreal-engine) 和 [Ray Tracing Performance Guide](https://dev.epicgames.com/documentation/en-us/unreal-engine/ray-tracing-performance-guide-in-unreal-engine)；引擎实验功能可能随小版本变化。

## 17. 卸载

1. 关闭 Unreal Editor。
2. 删除 `项目/Plugins/PathTracingQuickRender/`。
3. 如项目不再使用 Path Tracing，可自行恢复项目的 Ray Tracing、Path Tracing 和 Skin Cache 设置。

插件不会在 `/Game` 中创建持久资产，输出图片保留在 `Saved` 目录中，可按需删除。
