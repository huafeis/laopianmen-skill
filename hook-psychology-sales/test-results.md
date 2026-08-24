# 压力测试结果 — hook-psychology-sales

## 测试概要
- 测试集: `test-prompts.json`（3 should_trigger + 2 should_not_trigger + 1 edge_case）
- 盲测: 独立 sub-agent 模拟 skill 路由器，对 18 条关键 prompt（含跨 skill 混淆诱饵）判断激活目标

## 逐条结果
| id | 类型 | prompt 摘要 | 判定 | 结果 |
|---|---|---|---|---|
| should-trigger-01 | 正向 | 产品卖不动怎么设计成交 | 应激活 hook-psychology-sales | ✅ |
| should-trigger-02 | 正向 | 免费送引流后面靠什么赚 | 应激活 hook-psychology-sales（盲测确认：落点是'后面怎么赚钱'→入口-后端链路） | ✅ |
| should-trigger-03 | 正向 | 怎么提高复购和客单价 | 应激活 hook-psychology-sales | ✅ |
| should-not-trigger-01 | 诱饵 | 免费送手机是不是骗局 | 应激活 project-vet-check（不激活本 skill，镜像测试） | ✅ |
| should-not-trigger-02 | 诱饵 | 抖音带货从哪个渠道获客 | 应激活 traffic-channel-pick（不激活本 skill） | ✅ |
| edge-01 | 边界 | 新品定价 9.9 还是 99 | 价值感知定价确定区间，冷启动可低价，不能只答数字 | ✅（合理边界行为） |

## 结论
**通过率: 6/6 = 100%**（要求 ≥80%）。与镜像 skill（vet-check 识别 vs 本 skill 设计）的混淆测试通过，关键词"骗局/是不是"能正确路由到 vet-check。
