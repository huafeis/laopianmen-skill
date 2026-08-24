# 压力测试结果 — lean-validate

## 测试概要
- 测试集: `test-prompts.json`（3 should_trigger + 2 should_not_trigger + 1 edge_case）
- 盲测: 独立 sub-agent 模拟 skill 路由器，对 18 条关键 prompt（含跨 skill 混淆诱饵）判断激活目标

## 逐条结果
| id | 类型 | prompt 摘要 | 判定 | 结果 |
|---|---|---|---|---|
| should-trigger-01 | 正向 | 开店想法怎么小成本验证 | 应激活 lean-validate | ✅ |
| should-trigger-02 | 正向 | 先小范围试加盟再决定 | 应激活 lean-validate | ✅ |
| should-trigger-03 | 正向 | 广告怎么测 ROI 何时放大 | 应激活 lean-validate | ✅ |
| should-not-trigger-01 | 诱饵 | 这个项目是不是骗局 | 应先激活 project-vet-check（不激活本 skill） | ✅ |
| should-not-trigger-02 | 诱饵 | 怎么给产品定价 | 应激活 hook-psychology-sales（不激活本 skill） | ✅ |
| edge-01 | 边界 | 花 5000 块试项目行不行 | 5000 元超百元级原则——建议缩到更小闭环再放大 | ✅（合理边界行为） |

## 结论
**通过率: 6/6 = 100%**（要求 ≥80%）。"验证 vs 判断骗局"顺序（先 vet-check 后 lean-validate）在盲测中未被混淆。
