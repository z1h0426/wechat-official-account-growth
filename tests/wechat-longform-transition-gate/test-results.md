# 压力测试结果：wechat-longform-transition-gate

- 测试日期：2026-08-02
- 测试方式：独立 agent 盲测；隐藏测试类型与预期
- 原始盲测记录包含本机流水线细节，未纳入公开仓库；本文件保留可复核的汇总结果。
- 总计：7 / 7 通过（100%）
- `should_trigger`：3 / 3
- `should_not_trigger`：2 / 2（诱饵零误触发）
- `edge_case`：2 / 2

## 关键观察

- 全新账号 T04 正确路由到 `wechat-cold-start-experiment`。
- 纯筛图 T05 正确路由到 `wechat-image-value-filter`。
- 纯摄影展示且无长文目标 T06 正确判为不应强制迁移。
- 数据不足但确有长文目标 T07 正确触发阶段门，并返回“继续观察”而非机械切换。

结论：组合门槛、反触发和跨 skill 区分全部通过，无需回炉。
