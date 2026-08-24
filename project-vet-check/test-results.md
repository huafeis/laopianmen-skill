# 压力测试结果 — project-vet-check

## 测试概要
- 测试集: `test-prompts.json`（3 should_trigger + 2 should_not_trigger + 1 edge_case）
- 盲测: 独立 sub-agent 模拟 skill 路由器，对 18 条关键 prompt（含跨 skill 混淆诱饵）判断激活目标

## 逐条结果
| id | 类型 | prompt 摘要 | 判定 | 结果 |
|---|---|---|---|---|
| should-trigger-01 | 正向 | 稳赚不赔返利项目靠谱吗 | 应激活 project-vet-check | ✅ |
| should-trigger-02 | 正向 | 先交 500 保证金正常吗 | 应激活 project-vet-check | ✅ |
| should-trigger-03 | 正向 | 微商囤货拉人是传销吗 | 应激活 project-vet-check | ✅ |
| should-not-trigger-01 | 诱饵 | 找冷门生意方向 | 应激活 niche-demand-mining（不激活本 skill） | ✅ |
| should-not-trigger-02 | 诱饵 | 设计免费送引流活动 | 应激活 hook-psychology-sales（不激活本 skill，镜像 skill 测试） | ✅ |
| edge-01 | 边界 | 加盟奶茶店前查什么 | 部分激活：查负面/倒闭率，并建议 lean-validate 小成本验证 | ✅（合理边界行为） |

## 结论
**通过率: 6/6 = 100%**（要求 ≥80%）。与镜像 skill（hook-psychology-sales 设计 vs 本 skill 识别）的混淆测试通过，未误触发。
