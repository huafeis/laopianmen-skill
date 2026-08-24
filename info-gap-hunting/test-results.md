# 压力测试结果 — info-gap-hunting

## 测试概要
- 测试集: `test-prompts.json`（3 should_trigger + 2 should_not_trigger + 1 edge_case）
- 盲测: 独立 sub-agent 模拟 skill 路由器，对 18 条关键 prompt（含跨 skill 混淆诱饵）判断激活目标

## 逐条结果
| id | 类型 | prompt 摘要 | 判定 | 结果 |
|---|---|---|---|---|
| should-trigger-01 | 正向 | 怎么系统地找信息差生意 | 应激活 info-gap-hunting | ✅ |
| should-trigger-02 | 正向 | 相机跨平台价差能做什么 | 应激活 info-gap-hunting | ✅ |
| should-trigger-03 | 正向 | 无货源一件代发想试试 | 应激活 info-gap-hunting | ✅ |
| should-not-trigger-01 | 诱饵 | 理财项目是不是资金盘 | 应激活 project-vet-check（不激活本 skill） | ✅ |
| should-not-trigger-02 | 诱饵 | 奶茶店怎么引流获客 | 应激活 traffic-channel-pick（不激活本 skill） | ✅ |
| edge-01 | 边界 | 低价电影票能买吗 | 提示先防骗检查再谈套利 | ✅（合理边界行为） |

## 结论
**通过率: 6/6 = 100%**（要求 ≥80%）。诱饵全部正确路由到兄弟 skill，未误触发。边界案例（低价票）正确导向先防骗、后套利的组合判断。
