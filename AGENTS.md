# AGENTS

- 库名 `blackengine-spine-sdk` 0.1.0，单入口 `src/sdk.wang`；不要拆多文件（Wang 不跨文件导出类型）。
- 依赖：`wang.toml` 中 `spine = { path = "../BlackEngine/packages/spine43" }`，源码内 `import spine;`。
- 规则：无墙钟、无随机、无全局可变状态、无文件/GPU 访问；时间只来自 `tick(dt)`。
- 类字段公开访问；`let` 绑定对象可变字段，重新赋值用 `var`。
- 字符串字面量里不要出现裸 `{`（会被当插值），JSON fixture 用 `r##"..."##`。
- 改动后必跑：`wang check`、`wang test tests\sdk.test.wang -j 1`；`--native` 目前因上游 spine43 使用 `bytes` 在 AOT 不支持，勿回归解释器结果。
- 换装/精灵覆盖修改骨架实例；文档与测试必须保持"每实例各自加载"的约束。
- 不支持的 Spine 特性（事件时间线、slot 时间线、outline、PMA 等）不要假装支持，写进 docs/limits.md。