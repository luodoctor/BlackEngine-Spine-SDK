# 支持矩阵与限制

## 能力（本 SDK 提供）

| 能力 | 状态 | 说明 |
| --- | --- | --- |
| 加载与校验 | done | `bounded_load` + `atlas_load`；`validate` 检查 4.3 版本、槽位附件、图集区域、越界、附件类型 |
| 8 轨播放 | done | play / play_once / play_if_changed / try_play / queue（每轨 1 待播）/ stop / speed / alpha / pause / visible |
| 事件 | done | START / COMPLETE / LOOP，固定 64 条有界队列 + `dropped` 计数 |
| 换装 | done | 皮肤内附件切换、隐藏、合成 region 精灵（`@sdk_override`）、单槽/全量恢复 |
| 挂点 | done | 按骨世界矩阵输出位置/旋转/缩放，局部点变换 |
| 批次输出 | done | `spine.surfaces_into`（region + mesh），多实例 `Scene` 仿射拷贝追加 |
| 烘焙 | done | 固定 FPS 本地姿态缓存（CPU，非 GPU 烘焙） |
| 软件光栅 | 上游 | `spine.atlas_new/render` 仍在 `spine43`，SDK 不重复封装 |
| GPU 蒙皮 | BlackEngine | `src/business/spine_gpu.wang`（WGL OpenGL 4.3 计算着色器），本库不依赖窗口/GPU |

## 不支持（底层 `spine43.wang` 子集边界）

- 事件时间线（`events`）、slot 颜色/附件时间线、IK/transform/physics 约束时间线（动画仅骨骼时间线）。
- Slot 混合模式实际合成、mesh 高级约束、deform 时间线。
- outline shader、UUID 附加特性、PMA（预乘 alpha）纹理、旋转/裁剪/多页图集、region 旋转 `rotate != 0`。
- 官方 Spine Runtime 二进制/RTTI；本库是纯 Wang 子集实现，不保证与全部导出文件兼容，不支持的特性在加载或校验阶段报错而非静默降级。
- `set_sprite` 生成附件 `rotation=0`、`scale=1`；不继承原附件旋转。
- 无 GPU 烘焙、无合批排序（Scene 仅按追加顺序输出四边形）。

## 已知环境问题

- `wang run` 运行含动画的骨架时，解释器在 `spine43` 动画解析路径栈溢出（`has overflowed its stack`），与 SDK 无关（同样 JSON 直接在 BlackEngine 解析也复现）；`wang test` 使用更大栈，示例与测试均用 `wang test ... -j 1` 运行。
- `wang test --native` 报 `AOT does not support type byte[] yet`，来自上游 `spine43.wang` 的 `bytes` 字段；BlackEngine 自身 `tests/spine43.test.wang --native` 同样失败，SDK 解释器 10/10 通过。

## 版本依赖

- `blackengine-spine43` ≥ 0.3.0（`../BlackEngine/packages/spine43`）。
- `spine43.wang` 变更 `Attachment`/`Quad`/`Batch`/`State` 字段时需同步本库并回归测试。