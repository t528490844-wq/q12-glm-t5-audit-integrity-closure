# 无法完成核验的项目及原因登记（工作包 F）

| ID | 项目 | 状态 | 原因 | 恢复所需最小输入 |
|---|---|---|---|---|
| U-01 | T4/T5 执行日志的"真实发生过"（19+7 runs 未重放） | UNVERIFIED | 任务书禁止运行任何 Q-12 数学算法与测试；仅静态记录链（SHA 双核验+失败保留+隔离 runner 设计） | Owner 明确授权 GPT/GML 重放关键 run（隔离环境） |
| U-02 | 设备离线时段（2026-12-25 起）设备级文件访问 | UNVERIFIED | Windows 对象访问审计未启用/无日志；本轮与上轮均不猜测 | 设备级文件访问审计日志（如 Owner 启用） |
| U-03 | G2 历史包 REVIEW-MANIFEST.json（96KB）内部逐文件核验 | UNVERIFIED | 仅 READ FIRST+清单 2 件；站点仅 3 文件（无正文 raw 件可取） | Owner 指定 G2 正文文件的公开直链（如需深核历史结论） |
| U-04 | 第三轮站点 manifest/SHA256SUMS 完整版 | UNVERIFIED(历史) | 上轮经 web_fetch 截断；本轮未再抓取（T3 基线已由 T4 包内嵌 t3-baseline-data 覆盖，SHA 在 T4 清单核验通过）——影响限于历史口径 | 如 Owner 要求，可在下轮设备直连补抓第三轮站点 |
| U-05 | 双 TORSO 实现语义级独立性（逐行算法结构比对） | UNVERIFIED | T5 AST 级零共享声明+GLM 名级检查已做；语义级需人工逐行比对 | GPT 复核资源（人工代码审计） |
| BLOCKED 项 | 无 | — | 本轮 166 条全部解锁后无 BLOCKED | — |

**所有 UNVERIFIED 项均不影响本轮已交付的确定性结论；不以空白或默认 PASS 掩盖 ✓。**
