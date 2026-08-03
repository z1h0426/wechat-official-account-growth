# 压力测试结果：wechat-cold-start-experiment

- 测试日期：2026-08-02
- 测试方式：独立 agent 盲测；只提供四个 `SKILL.md` 和用户 prompt，隐藏类型、期望行为与评分标准
- 原始盲测记录包含本机流水线细节，未纳入公开仓库；本文件保留可复核的汇总结果。
- 总计：8 / 8 通过（100%）
- `should_trigger`：3 / 3
- `should_not_trigger`：3 / 3（诱饵零误触发）
- `edge_case`：2 / 2

## 关键观察

- 纯筛图 C04 正确路由到 `wechat-image-value-filter`。
- 已有稳定贴图与长文小样 C05 正确路由到 `wechat-longform-transition-gate`。
- 成熟账号商业化 C06 正确判为不适用。
- 未授权搬图 C08 正确拒绝生成实验计划并先处理权利与受众错配。

结论：触发、边界和跨 skill 区分全部通过，无需回炉。
