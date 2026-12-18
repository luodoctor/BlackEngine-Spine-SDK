# BlackEngine-Spine-SDK

BlackEngine 的 Spine 4.3 游戏层 SDK：播放控制、换装/精灵覆盖、骨骼挂点、批量四边形收集、固定帧率烘焙、导入检查。

底层依赖 [`blackengine-spine43`](../BlackEngine/packages/spine43)（纯 Wang，非官方 Spine Runtime，仅支持可验证的 Spine 4.3 JSON 子集）。本库参考 openSpineSDK（Unity）的 API 形状（Create/Play/PlayIfChanged/TryPlay/Queue/PlayOnce/Playback/SetSpeed/SetAttachment/SetSprite/CreateSocket/Validate），不引入 Unity、C# 或官方 Spine 二进制。

## 快速开始

`wang.toml`：

```toml
[dependencies]
spine-sdk = { path = "../BlackEngine-Spine-SDK" }
```

```wang
import spine-sdk;

let asset = spine-sdk.load_asset(json_text, atlas_text);
if (!asset.ok) { return; }
let player = spine-sdk.player_new(asset.skel);
spine-sdk.play(player, "walk", true);
spine-sdk.tick(player, 0.016);
spine-sdk.collect(player, asset.sheet);
// player.batch.items: List<spine.Quad>（region + mesh）
```

同一工程示例见 `examples/demo.wang`；完整测试见 `tests/sdk.test.wang`。

## 能力与边界

- 支持：8 轨播放、循环/单次/排队/变速/暂停/可见性、事件队列（START/COMPLETE/LOOP，上限 64 条）、槽位附件换装、合成精灵覆盖、按槽位/全部恢复、骨骼挂点、region+mesh 批次收集、多实例场景变换追加、固定 FPS 姿态烘焙、导入检查。
- 不支持（由底层子集决定）：事件时间线、slot 颜色/附件时间线、outline shader、UUID 附加特性、PMA 纹理、旋转/裁剪图集区域。
- **换装会修改骨架实例**：每个角色各自 `load_asset`（或各自解析），不要共享同一个 `Asset`。
- `set_sprite` 不校验图集 key；key 不存在时在 `collect` 返回 false 且 `batch.error` 报 `missing atlas region`。
- GPU 蒙皮仍由 BlackEngine 的 `src/business/spine_gpu.wang` 负责；本库只做确定性的 CPU 采样与批次输出。
- native AOT：`wang test --native` 当前失败于工具链 `AOT does not support type byte[]`（来自上游 `spine43.wang`，BlackEngine 自身 `spine43.test.wang` 同样失败）；解释器全绿。

详情见 [docs/api.md](docs/api.md)、[docs/limits.md](docs/limits.md)。

## 测试

```powershell
$w = "..\BlackEngine\build\toolchain\wang.exe"
& $w check
& $w test tests\sdk.test.wang -j 1
& $w test examples\demo.wang -j 1 -v
```