# API 参考

入口：`import spine-sdk;`（依赖名自定义，key 即导入别名）。所有函数无副作用之外的全局状态；返回值失败时保留原有状态或返回空对象，不抛异常。

## 加载与检查

| 函数 | 说明 |
| --- | --- |
| `load_asset(json_text, atlas_text) -> Asset` | `spine.bounded_load` + `spine.atlas_load`。每次调用解析全新骨架；**每角色各调一次** |
| `load_asset_skelonly(json_text) -> Asset` | 只加载骨架，`sheet` 为空（用于无图集逻辑） |
| `validate(skel, sheet) -> Report` | 版本（4.3.x）、绘制顺序槽位→附件→图集区域、图集矩形越界、不支持附件类型 |
| `report_text(report) -> string` | 单行摘要 + 逐行 `error:` / `missing:` / `out_of_bounds:` |
| `sdk_version() -> string` | 当前 SDK 版本 |

`Asset { ok, error, skel, sheet }`；`Report { ok, version, bones, slots, skins, animations, regions, page, page_width, page_height, missing, out_of_bounds, errors }`。

## Player（播放）

`player_new(skel) -> Player`，固定 8 轨（0–7）。事件常量：`EV_NONE=0`、`EV_START=1`、`EV_COMPLETE=2`、`EV_LOOP=3`。

| 函数 | 说明 |
| --- | --- |
| `play(p, name, loop)` / `play_on(p, track, name, loop)` | 从 0 开始播放，清空该轨排队，压入 START；未知动画/轨号返回 false |
| `play_once(p, name)` | 等价 `play(p, name, false)` |
| `play_if_changed(p, name, loop)` | 同名同循环且轨活跃时不重播、不压事件 |
| `try_play(p, name, loop)` | 动画存在才播放，否则保持现状返回 false |
| `queue(p, name, loop)` / `queue_on(p, track, name, loop)` | 每轨 1 个待播条目；轨空闲时立即播放 |
| `stop(p)` / `stop_track(p, track)` | 清轨、清排队、清名称 |
| `set_speed(p, speed) -> bool` | 0 ≤ speed ≤ 100 |
| `set_track_alpha(p, track, alpha) -> bool` | clamp 0..1，并写回活动轨 |
| `set_visible(p, visible)` | 隐藏时 `tick`/`collect` 不产出（collect 给空 ok 批次） |
| `set_paused(p, paused)` | 暂停时 `tick` 返回 false，不推进不采样 |
| `tick(p, dt) -> bool` | 推进全部活动轨 `dt * speed` 后采样；`dt<0`、`dt>3600`、暂停/隐藏返回 false |
| `sample(p) -> bool` | 不推进时间，仅重新采样当前姿态 |
| `playback(p, track) -> Playback` | `{ok, active, name, loop, time, duration, progress, complete}`；`complete` 仅非循环且 time≥duration |
| `pose(p) -> spine.Pose` | 当前采样姿态（供 `create_socket`、`collect`、外部 GPU 管线复用） |
| `has_animation(skel, name) -> bool` / `animation_names(skel) -> List<string>` | 查询动画 |
| `event_count(p) -> int64` / `read_event(p) -> Event` | 有界先进先出队列（上限 64，溢出丢最旧并 `player.dropped++`）；空队列返回 `kind=EV_NONE` |

`Event { kind, track, animation }`。`tick` 内一次性跨过多个循环周期时最多压入 8 条 LOOP 事件（时间仍正确取模）；非循环播完后若有排队动画，按溢出时间 `over` 继续推进，并链式处理其完成/循环。

## 换装与挂点

换装直接修改 `Player.skel` 的槽位 `attachment_name`，并记录该槽位首次被覆盖前的原值；`restore_*` 恢复后移除记录。

| 函数 | 说明 |
| --- | --- |
| `set_attachment(p, slot, attachment) -> bool` | 附件需存在于骨架皮肤（按 `spine.attachment_at` 解析）；`""` 等价隐藏 |
| `hide_slot(p, slot) -> bool` | 置空附件，该槽不产出四边形 |
| `set_sprite(p, slot, region_key, x, y, w, h) -> bool` | 生成唯一名 `@sdk_sprite_N` 的合成 region 附件，追加到 `@sdk_override` 皮肤并绑定槽位；`region_key` 不在此处校验，缺失时 `collect` 报 `missing atlas region` |
| `restore_slot(p, slot) -> bool` | 恢复单个槽位原附件 |
| `restore_all(p)` | 恢复所有被本 Player 覆盖的槽位 |
| `create_socket(p, bone) -> Socket` | 取当前姿态的骨世界矩阵（`spine.world_matrix`）：`{ok, bone, x, y, a, b, c, d, rotation, scale_x, scale_y}`；`rotation` 为 `atan2(b,a)` 角度 |
| `socket_point(socket, lx, ly) -> List<float64>` | 挂点局部坐标转世界 `[x, y]` |

## 渲染收集

| 函数 | 说明 |
| --- | --- |
| `collect(p, sheet) -> bool` | 调 `spine.surfaces_into` 写入 `p.batch`（region+mesh）；失败清空批次并写 `batch.error` |
| `batch(p) -> spine.Batch` | `{ok, error, items: List<spine.Quad>}`，复用对象，逐帧覆盖 |
| `scene_new() -> Scene` / `scene_clear(s)` | `Scene { ok, error, items: List<spine.Quad> }` 多实例输出列表 |
| `scene_append(s, batch, tx, ty, scale_x, scale_y) -> bool` | 把批次按仿射 `world=(tx+sx*x, ty+sy*y)` 深拷贝追加进 Scene（点、索引、UV、骨骼影响均复制，不与被复用的 Player 批次别名）；`sx/sy=0` 或源批次失败返回 false |
| `collect_into_scene(p, sheet, s, tx, ty, sx, sy) -> bool` | `collect` + `scene_append` 组合 |

`Quad` 字段沿用 `spine43`：region 用 `x/y/xx/xy/yx/yy`（中心 + 半轴向量）、`left/top/width/height` 指向图集矩形；mesh 额外有 `points`（世界坐标+UV+权重）与 `indices`。

## 烘焙（固定帧率本地姿态缓存）

| 函数 | 说明 |
| --- | --- |
| `bake(skel, name, fps, loop) -> Baked` | fps clamp 到 1..240；帧数 `floor(duration*fps)+1`，上限 2048；循环动画最后一帧按时间取模采样 |
| `bake_frame_at(b, time) -> int64` | 时间→帧索引（循环取模、非循环 clamp；无效返回 -1） |
| `bake_sample(skel, b, time, out) -> bool` | 把第 k 帧 7 个本地通道写入 `out.local` 并 `pose_update_world`；`out` 需由 `pose_new(skel)` 或 Player 姿态提供且骨骼数一致 |

`Baked { ok, error, name, fps, frames, loop, duration, bones, data }`；`data` 按帧-骨骼连续存 7 个 float：`x, y, rotation, scale_x, scale_y, shear_x, shear_y`。