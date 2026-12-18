# AGENTS

- 库名 `blackengine-spine` 1.0.0，单入口 `src/Spine.wang`；不要拆多文件（Wang 不跨文件导出类型）。
- 公开 API 全部 PascalCase，类字段 snake_case，内部 helper 可 snake_case。
- 本仓库自包含：`src/vendor/` 固定 `Spine43.wang`、`Bmath.wang`、`Image.wang`、`Png.wang` 快照；`src/Spine.wang` 用 `import "vendor/Spine43.wang" as Spine43;` 与 `import "vendor/Image.wang" as Image;`。同步引擎版时只改头部 import 与注释。
- 规则：无墙钟、无随机、无全局可变状态、无文件/GPU 访问；时间只来自 `Tick(dt)`。
- 类字段公开访问；`let` 绑定对象可变字段，重新赋值用 `var`。
- 字符串字面量里不要出现裸 `{`（会被当插值），JSON fixture 用 `r##"..."##`。
- 改动后必跑：`wang check src\Spine.wang`、`wang test tests\Spine.test.wang -j 1`（必须 14/14）；`Spine43.wang` 解析器不依赖 `bytes`/`AsBytes`，可用默认 `wang build`（native 目标）原生编译；开发期热更解释用 `wang run -w` / `wang build-lib`；Cranelift `--native` 测试仍受上游 `Math.Abs` 限制。
- 换装/精灵覆盖修改骨架实例；文档与测试必须保持"每实例各自加载"的约束。
- 不支持的 Spine 特性（事件时间线、slot 时间线、IK、deform、outline、PMA 等）不要假装支持，写进 docs/Spine.md 的限制段。