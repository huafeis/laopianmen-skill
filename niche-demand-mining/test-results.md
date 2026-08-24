# 压力测试结果 — niche-demand-mining

## 测试概要
- 测试集: `test-prompts.json`（3 should_trigger + 2 should_not_trigger + 1 edge_case）
- 盲测: 独立 sub-agent 模拟 skill 路由器，对 18 条关键 prompt（含跨 skill 混淆诱饵）判断激活目标

## 逐条结果
| id | 类型 | prompt 摘要 | 判定 | 结果 |
|---|---|---|---|---|
| should-trigger-01 | 正向 | 有什么冷门暴利小生意 | 应激活 niche-demand-mining | ✅ |
| should-trigger-02 | 正向 | 宠物殡葬需求是真的吗 | 应激活 niche-demand-mining（盲测确认：'需求是不是真的'正是本 skill 触发场景） | ✅ |
| should-trigger-03 | 正向 | 宠物用品怎么选品 | 应激活 niche-demand-mining | ✅ |
| should-not-trigger-01 | 诱饵 | 加盟项目靠不靠谱 | 应激活 project-vet-check（不激活本 skill） | ✅ |
| should-not-trigger-02 | 诱饵 | 抖音粉丝导微信变现 | 应激活 traffic-channel-pick（不激活本 skill） | ✅ |
| edge-01 | 边界 | 盲盒算冷门机会吗 | 检验需求 + 提示结合 project-vet-check 评估概率陷阱 | ✅（合理边界行为） |

## 结论
**通过率: 6/6 = 100%**（要求 ≥80%）。与 vet-check 的边界（"值不值得做" vs "需求是不是真的"）经盲测确认可正确区分。
