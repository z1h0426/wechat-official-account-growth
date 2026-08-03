# WeChat Official Account Growth Skills

一组面向微信公众号冷启动、图片内容筛选和长文迁移决策的 Codex skills。

它把“做公众号”拆成一个可复盘循环：诊断账号阶段、设计低成本实验、筛选主题一致且权利清晰的图片、记录反馈，再决定继续贴图、调整方向或逐步增加长文投入。

## 包含的 skills

| Skill | 用途 |
|---|---|
| `wechat-official-account-growth` | 综合入口：诊断阶段并输出下一周期运营计划 |
| `wechat-cold-start-experiment` | 设计有期限、可复盘的低成本冷启动实验 |
| `wechat-image-value-filter` | 检查图片的情绪价值、互动入口、受众一致性和权利风险 |
| `wechat-longform-transition-gate` | 判断继续贴图、混合过渡或逐步转向长文 |

## 安装

复制需要的 skill 目录到 Codex 用户 skills 目录：

```bash
cp -R skills/wechat-official-account-growth ~/.codex/skills/
cp -R skills/wechat-cold-start-experiment ~/.codex/skills/
cp -R skills/wechat-image-value-filter ~/.codex/skills/
cp -R skills/wechat-longform-transition-gate ~/.codex/skills/
```

重新开始一轮对话后即可调用。推荐从综合入口开始：

```text
使用 $wechat-official-account-growth，帮我制定公众号第一周的起号计划。

公众号主题：职场成长
目标读者：工作 1–3 年的新人
每周可投入时间：5 小时
现有素材：自己拍摄的办公、通勤和行业活动照片
```

## 能做什么

- 建立账号简报并判断冷启动、验证或迁移阶段
- 根据时间与素材约束规划 7–14 天内容实验
- 给出样本量、制作成本、观察指标和复盘规则
- 检查图片与长期定位是否一致
- 检查图片来源、版权、肖像和隐私风险
- 用稳定表现、受众匹配和长文小样判断是否提高长文占比

## 不做什么

- 不保证爆款、推荐量或涨粉数量
- 不支持未经授权搬图或规避平台规则
- 不把“每天发几条”或“达到 1000 阅读”当成通用公式
- 不替代法律意见、成熟账号商业化方案或单篇文章写作工具

## 测试

仓库顶层的 `tests/` 按 skill 分目录保存：

- `test-prompts.json`：触发与边界测试
- `test-results.md`：独立盲测汇总

当前四个 skills 共完成 31 条路由测试，汇总通过率为 100%。该结果验证的是调用边界，不代表运营结果保证。

## 文档

- [方法论精华](docs/DIGEST.md)
- [术语表](docs/GLOSSARY.md)

## 来源与版权

方法论的起点来自蜗牛King（[@isnail](https://x.com/isnail)）发布的 X Article：
[《2026最快的公众号起号方式：贴图起号保姆级教程》](https://x.com/isnail/status/2082756218171412564)。

仓库没有收录完整原文或原始图片，仅保留必要的短引用、出处和独立改写的方法论。详见 [NOTICE.md](NOTICE.md)。

本仓库代码与原创文档采用 [MIT License](LICENSE)。第三方短引用仍归原作者所有。

## 安全

仓库不包含可执行脚本、二进制文件、外部依赖、凭据或遥测。发现安全问题时，请按 [SECURITY.md](SECURITY.md) 报告。
