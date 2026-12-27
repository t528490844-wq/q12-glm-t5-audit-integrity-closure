# T5 未获取文件逐项追踪与恢复结果（工作包 A2/A3）

## 上轮判定的自我纠正（必读）
上一轮（Q12-GLM-T5-Independent-Proof-Audit-04）记录：T5 站点将 manifest 子目录结构平面化、166 条目中约 118 条无法按路径核验（F-T5A-01）。**本轮实测推翻该判定：子目录路径全部可达**（决定性实验：12-execution-logs/T5_clav_strat_v1/logs__stdout.log 等子目录 URL 均返回 200 且 SHA 与 manifest 一致）。上轮 48/166 的覆盖面限制源于 GLM 自身的获取方法（仅使用 index 页平铺链接），不是站点限制。**F-T5A-01 状态改为：GLM 方法缺陷（已纠正），非 T5 发布缺陷。** 依据任务书 §六 B4 直接纠正并保留原始判断。

## 恢复方法
按 manifest 原始子目录路径逐条构造 URL（`.../Q12-P2.1-Fourth-Round-Evidence-Verification-And-Proof-Closure/<manifest_path>`），逐条下载并双校验（SHA-256 + 字节数对 manifest 声明）。**逐条明细见 01-T5-MANIFEST-RECONSTRUCTION.csv 与 03-T5-FILE-INTEGRITY-RESULTS.csv。**

## 完整性结论（分类数量可加总回总数）
| 分类 | 数量 |
|---|---|
| VERIFIED_EXACT | **166** |
| VERIFIED_METADATA_ONLY | 0 |
| MISMATCH | 0 |
| MISSING | 0 |
| AMBIGUOUS | 0 |
| BLOCKED | 0 |
| **总计** | **166 = manifest 总记录数 ✓** |

- manifest 重复路径检查：0 条重复 ✓（A4.7）。
- manifest 未列出的站点文件：站点点缀文件（index.html、镜像 .txt 对应件）不属 manifest 交付清单，镜像件与源件逐字节一致性由 T5 自身 66-checks 覆盖并经本审计抽验 ✓。
- **A4 归档交叉核验说明**：T5 站点无单一 zip 归档可取；本审计以"文件树逐条下载+逐条 SHA 核验"替代，全部 166 条 VERIFIED_EXACT，**不构成以平铺集合冒充归档**（每条均按 manifest 原始路径独立取得并核验）。
- 上轮"约 118 条"的粗略口径正式作废，以本轮逐项 166 条明细为准。
