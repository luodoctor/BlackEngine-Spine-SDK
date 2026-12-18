# BlackEngine-Spine

BlackEngine 的 Spine 4.3 游戏层模块，独立发行镜像。公开 API 全部 PascalCase，`import Spine;` 即可使用。

> 规范实现位于 BlackEngine 仓库 `src/lib/Spine.wang`（内置模块，包清单 `packages/spine`，文档 `docs/Spine.md`）。本仓库同步发布独立树：`src/Spine.wang` 为引擎版镜像（import 改为相对 vendor 路径），`src/vendor/` 固定 `Spine43.wang`、`Bmath.wang`、`Image.wang`、`Png.wang` 快照，仓库自包含、无外部依赖。

底层是纯 Wang 的 Spine 4.3 子集（非官方 Spine Runtime）。API 形状参考 openSpineSDK（Unity）的 Create/Play/PlayIfChanged/TryPlay/Queue/PlayOnce/Playback/SetSpeed/SetAttachment/SetSprite/CreateSocket/Validate，并补齐多轨队列、事件、皮肤切换、槽位颜色、烘焙回放与预览校验；不引入 Unity、C# 或官方 Spine 二进制。

## 快速开始

作为路径依赖引入（依赖 key 即导入名）：

```toml
[dependencies]
Spine = { path = "../BlackEngine-Spine-SDK" }
```

```wang
import Spine;

let asset = Spine.LoadAsset(json_text, atlas_text);
if (!asset.ok) { return; }
let player = Spine.PlayerFromAsset(asset);
Spine.Play(player, "walk", true);
Spine.Tick(player, 0.016);
Spine.Collect(player, asset.sheet);
let batch = Spine.Batch(player);
```

引擎内则直接 `import Spine;`（依赖 `packages/spine`）。示例见 [examples/Demo.wang](examples/Demo.wang)，完整测试见 [tests/Spine.test.wang](tests/Spine.test.wang)，API 文档见 [docs/Spine.md](docs/Spine.md)。

## 能力与边界

- 支持：8 轨播放、单次/排队（每轨最多 8 个）、变速/暂停/可见性、每轨独立 alpha 与循环切换、瞬时 seek；事件队列（START/COMPLETE/LOOP/INTERRUPT，容量 64，溢出计 DropCount）；槽位附件换装、皮肤优先级切换、合成精灵覆盖、槽位颜色与恢复；骨骼挂点；region+mesh 批次收集；场景平移缩放合成；固定 FPS 姿态烘焙与 BakedPlayer 回放；软件预览哈希；导入校验与图集诊断。
- 不支持（由底层子集决定）：事件时间线、slot 颜色/附件时间线、IK / transform / physics、deform、混叠合成、outline shader、UUID 附加特性、PMA 纹理、旋转/裁剪图集区域、多页图集。
- **换装会修改骨架实例**：每个角色各自 `LoadAsset`，不要共享同一个 `Asset`。
- `SetSprite` 不校验图集 key；不存在时在 `Collect` 返回 false，`Batch(player).error` 报 `missing atlas region`。
- `RenderPreview*` 只绘制 region 附件，mesh 跳过。
- 本模块不依赖窗口/GPU；GPU 蒙皮由 BlackEngine 的 `spine_gpu.wang` 负责。
- 原生兼容：`Spine43.wang` JSON 解析器不依赖 `bytes`/`AsBytes`，可用默认 `wang build`（native 目标）原生编译；热更开发用 `wang run -w` / `wang build-lib`；Cranelift `--native` 测试当前受上游 `Math.Abs` 未实现限制，`wang test` 解释器全绿。`wang run` 加载含 animations 的骨架会触发上游解释器栈溢出（无动画骨架正常），请用 `wang test` 路径验证。

## 测试

```powershell
$w = "..\BlackEngine\build\toolchain\wang.exe"
& $w check src\Spine.wang
& $w test tests\Spine.test.wang -j 1
```

结果：`check` 通过（5 模块 / 249 函数 / 42 struct）；`tests/Spine.test.wang` 解释器 14/14 通过。