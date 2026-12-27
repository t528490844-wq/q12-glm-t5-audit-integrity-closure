# 216 项 L1-L5 确定性汇总与复算方法（工作包 B5）

## 复算方法（可确定性重放）
1. 输入：冻结 T4 矩阵 `10-144-obligation-matrix.json`（本地快照，该件 SHA 已在 T4 站点清单核验通过），取 `full_216_mapping` 逐格。
2. 逐格读取五级字段（L1_research_evidence_exists … L5_formal_test_passed）写入 04-CSV。
3. 独立判断列按确定性规则生成（可从 CSV 列复算）：L4=True→PASS；elif L2=True→RESEARCH-VALIDATED-CASE-LEVEL(PARTIAL)；elif part_id∈{1,3,6,7,16,17}→NOT-PROVEN(UG-gap-bound)；else→NOT-PROVEN(L2-not-established)。
4. 差异检查：05-CSV 对 T5 冻结矩阵、上轮 GLM CSV、本轮矩阵三方逐项——**全部字段差异=NONE（三方一致）**。

## 复算结果（从 216 行明细直接统计）
| 层 | true 数 | 说明 |
|---|---|---|
| L1 | 216/216 | 每格义务映射与定义齐备（15 必填字段全） |
| L2 | 60/216 | 仅 12 简单部件 × {SC-01,02,03,05,11}（12×5=60 ✓）；复杂 6 部件额外 72 格全 0 |
| L3 | 216/216 | 证据绑定与可追溯性齐备（evidence_files_and_sha256 非空） |
| L4 | 0/216 | 正式软件测试通过=0 |
| L5 | 0/216 | 正式数学证书通过=0 |
| 独立判断分布 | RESEARCH-VALIDATED-CASE-LEVEL 60 / NOT-PROVEN(L2-not-established) 84 / NOT-PROVEN(UG-gap-bound) 72 | 合计 216 ✓ |

## 严格红线执行确认
- 证据文件存在≠数学证明 ✓（L1 216 不推导 L2）；
- 报告声称≠测试实际通过 ✓（L4=0）；
- 研究原型≠正式软件测试 ✓（L2=60 不推导 L4）；
- 有限案例≠全域证明 ✓（60 格标注 CASE-LEVEL）；
- L3≠L4/L5 ✓；NOT-RUN/UNVERIFIED/PARTIAL 未转 PASS ✓。
