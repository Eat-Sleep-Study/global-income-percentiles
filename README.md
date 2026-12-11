# 全球薪资中位数与收入百分位研究

**V2.0 证据审计版 · 资料截点 2026-12-11**

把「工资」「收入」「居民可支配收入」三种分母拆开，逐条标出统计对象、时期、单位与证据等级的一份可复算研究。本版替换 V1 的平均工资主榜。

**规模：** 146 组统计序列 · 330 个分位或比率数值 · 43 个有数据的经济体（目标池 53，其中 10 个未取得可核实数据）· 33 条原始资料入口。

---

## 从哪种格式读

| 格式 | 入口 | 说明 |
|---|---|---|
| **网页版（推荐）** | [`index.html`](index.html) | 单文件交互页面，含分位表、来源锚点与情景工具；不依赖外部库，离线可用 |
| PDF | [`global_income_percentiles_v2.pdf`](global_income_percentiles_v2.pdf) | 排版定稿，适合打印与引用 |
| Word | [`global_income_percentiles_v2.docx`](global_income_percentiles_v2.docx) | 可编辑版本 |
| Excel | [`global_income_percentiles_v2.xlsx`](global_income_percentiles_v2.xlsx) | 分表数据，便于透视与作图 |
| CSV | [`global_income_percentiles_v2.csv`](global_income_percentiles_v2.csv) | 330 行长表，20 个字段（分母类型、时期、单位、证据等级、来源编号、口径限制等） |
| JSON | [`global_income_percentiles_v2.json`](global_income_percentiles_v2.json) | 结构化版本，含 `rows` / `sources` / `target_economies` / `systems` |
| EPUB | [`global_income_percentiles_v2.epub`](global_income_percentiles_v2.epub) | 电子书阅读器用 |
| Markdown | [`global_income_percentiles_v2.md`](global_income_percentiles_v2.md) | 纯文本正文源，便于 diff |

**两篇附文**（方法与证据链，读结论前建议先看）：

- [`global_income_percentiles_v2_methods.md`](global_income_percentiles_v2_methods.md) —— 研究方法与数据缺失清单
- [`global_income_percentiles_v2_sources.md`](global_income_percentiles_v2_sources.md) —— 逐条原始资料与入口

> 在线阅读入口：**https://eat-sleep-study.github.io/global-income-percentiles/**。在 GitHub 仓库首页点 `index.html` 看到的是源码，看渲染后的网页请用这个地址。

## 章节

1. 研究结论与覆盖范围
2. 方法：先固定统计对象，再谈排名
3. 中国全国：居民中位数不是工资
4. 中国：真实区域工资门槛
5. 中国：学历、工龄与岗位
6. 中国：重庆行业分布
7. 国际：直接工资分位数
8. 国际：中位数倍数与收入位置
9. 欧洲：同口径付薪时薪中位数
10. 国际：其他已核验中位数
11. 数据缺失与可复算研究路线

另有 33 条来源条目（CN / EU / US / UK / AU / HK / SG / NZ / TW / MO / OE / CA 系列），逐条标注发布机构、期次与定位。

## 阅读约定（务必先读）

- **三种分母不可混用。** A 受雇劳动者（工资薪金）、B 就业人员（含自雇劳动所得）、C 居民（家庭人均可支配收入或个人全来源收入）。C 内部也不可互换。
- **Pq 是累计 q% 的收入门槛**，不是「精确打败 q% 的人」。并列与四舍五入会让「严格超过」和「不超过」产生差异；相邻门槛之间默认报告区间。
- **年薪 ÷ 12 只是全年月均等值**，不是某月固定工资；每付薪小时、通常工时、实际工时是三件事。
- **资料截点不等于数据所属年份。** 欧洲协调 SES 仍是 2022 参考月，2026 年更新数据库不等于 2026 年工资。
- **不制造虚假精度。** 数据缺口真实存在（缺全国受雇者微观数据、P95/P99、同年购买力、完整城市交叉分组），空位就标空位。

## 数据来源与许可

- **原始数据版权归各发布机构**（国家统计局、人社部、Eurostat、BLS、ONS、ABS、OECD、各地统计处等）。引用、转载或商业使用请遵守原机构条款，本仓库不代表任何机构立场，也不是官方发布。
- 本仓库的整理、方法与网页代码以 [MIT 许可](LICENSE) 发布，保留版权声明即可使用与再分发。
- 维护：Eat-Sleep-Study · 2026-12

## 使用提醒

分位数研究容易被误读成「排名」。这份材料刻意不给国家排名，只给「已核验的、带口径说明的数值」。做跨国比较前，先回到 CSV 的 `scope`、`limit`、`unit` 三列确认口径是否可比。
