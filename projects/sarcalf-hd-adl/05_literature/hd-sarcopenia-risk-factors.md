# 血液透析病人肌少症的相關因素：文獻證據分級整理

**日期：** 2026-11-28　｜　**用途：** 支持 v0.2 計畫「透析組內部因素」次要目的與校正變項的選擇
**查詢方式：** PubMed，優先找系統性回顧／統合分析（SR/MA）與世代研究；每篇 DOI 皆經 PubMed 核對，查不到的標 TODO。

---

## 先講結論（給長官的一段話）

> 目前文獻**還不能**證明哪個因素「直接造成」透析病人的肌少症。絕大多數研究是橫斷面（同一時間點量一次），只能說「有相關」。
> 證據最一致的是：**年紀大、糖尿病、BMI 低、發炎（CRP 高）**，這四項已經有統合分析支持。
> 透析本身特有的因素（**透析年資、代謝性酸中毒、維生素 D 缺乏、運動量少**）有研究支持，但證據等級較低或結果不一致。
> 「透析時胺基酸流失、肌肉分解增加」是**機轉**證據（8 人的生理實驗），說明為什麼會有關，但不能當成臨床上的因果證明。

---

## 小教室：為什麼不能說「直接造成」？

| 研究設計 | 能回答什麼 | 白話比喻 |
|---|---|---|
| 隨機對照試驗（RCT） | 因果 | 抽籤決定誰吃藥，差別才是藥造成的 |
| 世代研究（追蹤） | 時間先後 → 較接近因果 | 先看誰維生素 D 低，一年後看誰肌肉變少 |
| 橫斷面研究 | 只有相關 | 同一天拍一張照片：肌少症的人糖尿病比較多，但不知道誰先誰後 |
| 機轉研究 | 「為什麼可能」 | 實驗室裡看到肌肉在透析時被分解 |
| 統合分析（MA） | 把多篇合起來看「是否一致」 | 如果合起來的都是橫斷面，結論仍只是「相關」 |

**OR（勝算比）怎麼讀：** OR = 1.96 → 有這個因素的人，肌少症勝算約是沒有的人的 2 倍。OR = 0.76 → 每多 1 單位，勝算降為 0.76 倍（＝保護因子）。95% CI 不包含 1 才算有統計意義。

---

## 1. 證據分級總表

| 等級 | 因素 | 方向 | 主要證據 | 白話說明 |
|---|---|---|---|---|
| **A 強**（多篇 SR/MA 一致） | 年紀大 | ↑ 風險 | Zhang Y 2025 MA（15 篇、2,904 人，SMD 0.76）；Leng 2025、Hou 2025 兩篇預測模型 SR 都把年齡列為最常見預測因子 | 肌少症本來就隨年紀增加，透析病人也一樣 |
| | 糖尿病 | ↑ 風險 | Jin 2026 MA（58 篇、15,425 人，CKD 全體 OR 1.96；**血液透析次群組也顯著**）；Zhang Y 2025 MA（透析 OR 1.43） | 胰島素阻抗影響肌肉合成 |
| | BMI 低 | ↑ 風險（BMI 高是保護） | Jin 2026（每 +1 kg/m² OR 0.76，血液透析次群組也顯著）；Zhang Y 2025（SMD −0.50） | 吃不夠、體重低的人肌肉也少 |
| **B 中**（SR 有支持，但多來自橫斷面） | 發炎（CRP 高） | ↑ 風險 | Jin 2026：**非透析** CKD 次群組顯著（血液透析次群組未列為顯著）；Leng 2025 預測模型常見因子；Massini 2023 回顧機轉 | 慢性發炎會加速肌肉分解 |
| | 運動少／身體活動低 | ↑ 風險（規律運動是保護） | Jin 2026 血液透析次群組：規律運動為保護因子；Yuenyongchaiwat 2021（104 人，OR 3.23）；Jauwerissa 2023（96 人，高身體活動 OR 0.31） | 最有機會**介入改變**的因素；Zhang L 2025 網絡統合分析（89 篇 RCT）顯示運動能改善透析病人握力與體能 |
| | 代謝性酸中毒（CO₂ 結合力低） | ↑ 風險 | Jin 2026 血液透析次群組：CO₂ 結合力每 +1 mmol/L 為保護因子 | 酸中毒會活化肌肉分解路徑（Massini 2023） |
| | 維生素 D 缺乏 | ↑ 風險 | Hori 2024（95 位血液透析，25(OH)D <10 ng/mL aOR 5.60）；Wang L 2026 **前瞻世代**（221 位**腹膜**透析，25(OH)D <20 追蹤 12 個月肌肉惡化 OR 3.18；≥60 歲 OR 5.59） | 唯一找到有時間先後的證據，但是腹膜透析，不能直接套到血液透析 |
| **C 不一致** | 透析年資 | 可能 U 形 | Mondini 2025（983 人、19 中心）：整體無關；排除血液透析過濾後，**剛開始（3–11 月）與最久（≥77 月）**兩端風險較高（aOR 約 3） | 不要當直線變項分析，建議**分組** |
| | 血磷 | 磷高反而是保護 | Jauwerissa 2023（OR 0.68） | 磷高通常代表吃得多（營養指標），**不是**要讓病人磷高 |
| | 憂鬱 | ↑ 風險 | Yuenyongchaiwat 2021（OR 4.92，單中心） | 只有單篇，方向合理 |
| **D 機轉** | 透析中胺基酸流失、肌肉分解增加 | — | Raj 2007（8 位血液透析病人的同位素研究：透析時肌肉分解增加大於合成，補胺基酸也無法逆轉分解）；Massini 2023 回顧 | 解釋「為什麼透析可能跟肌少症有關」，是本研究主假說的生理基礎 |
| **未找到直接證據** | Kt/V（透析充分度）、PTH | — | TODO：本次 PubMed 查詢沒找到以肌少症為結果、品質夠的研究 | 可以收集，但只當探索性分析 |

**新透析病人的追蹤研究：** Moorthi 2020（183 位新透析病人，追蹤 2 年）發現年紀、用輔具、握力低與步速下降有關。它的結果是步速，不是肌少症，但支持「握力低是功能變差的早期訊號」。

---

## 2. 對本研究的意義（老實版）

1. **這是空白，也是賣點。** SR 作者自己都說現有研究「多為橫斷面、偏差風險高」（Leng 2025、Hou 2025）。我們同樣是橫斷面，但有**非透析對照組**、在**急診住院**場域、用 **AWGS 2019 完整診斷**，這三點在現有文獻中很少同時出現。
2. **透析組內部分析只能說「相關」。** 計畫書與摘要不要用「造成」「導致」，用「相關」「獨立相關」。
3. **住院長者本來就很多肌少症**（Ishida 2020 約一半），所以透析的「額外」關係可能不大，這點已在樣本數估算中處理（見 [`gpower-sample-size.md`](../04_analysis/gpower-sample-size.md)）。

---

## 3. 怎麼放進 v0.2 的分析（一步一步）

### 3.1 主模型（透析 vs 非透析）：不用改

主模型 7 個參數：透析、年齡、性別、糖尿病、共病指數（不含腎臟）、BMI、入院診斷。
文獻證據最強的**年齡、糖尿病、BMI 都已經在裡面**，等於文獻替我們的校正變項背書。

### 3.2 次要模型：多一個候選

| 變項 | 放哪裡 | 為什麼 |
|---|---|---|
| 白蛋白、CRP | 次要模型（原本就有） | 可能是透析 → 肌少症的中間路徑，放主模型會低估透析效果 |
| **CO₂／重碳酸根（新增建議）** | 次要模型 | 同理，酸中毒可能是透析病人特有的中間路徑 |

### 3.3 透析組內部模型：要注意人數上限

**白話算法：** 邏輯斯迴歸每放 1 個變項，大約需要 10 個「比較少的那一類」的人。
透析組 180 人，預期 65% 肌少症 → 有肌少症 117 人、**沒有肌少症 63 人**。少的那類是 63 人，所以**最多放約 6 個參數**（不是 11 個）。

**建議核心模型（6 個參數）：**

| 參數 | 變項 | 證據等級 |
|---|---|---|
| 1 | 年齡 | A |
| 2 | 糖尿病 | A |
| 3 | BMI | A |
| 4–5 | 透析年資分 3 組（<12 月／12–60 月／>60 月；以中間組為參考） | C（可能 U 形，所以分組） |
| 6 | 規律運動（是／否） | B |

**其他因素（白蛋白、CRP、CO₂、磷、Kt/V、25(OH)D）**：每次只加 **1 個**到核心模型，個別報告，標示為「探索性分析」。這樣不會因為變項太多而算出不穩定的結果，也能回答長官「那 XX 呢？」的問題。

---

## 4. 建議新增到 CRF 的欄位（待 MAY 確認）

| 欄位 | 來源 | 負擔 | 建議 |
|---|---|---|---|
| 透析前 HCO₃⁻ 或 total CO₂ | 病歷（透析室常規檢驗） | 低 | **建議加** |
| iPTH | 病歷（透析室定期檢驗） | 低 | 建議加（探索性） |
| 25(OH)D | 不一定有常規檢驗 | 中（可能要額外抽血、費用） | 有就填，沒有不強求 |
| 規律運動（過去 3 個月每週 ≥2 次、每次 ≥30 分鐘：是／否） | 問病人或家屬 | 低（1 題） | **建議加**；要更精細可用 IPAQ 簡版（Jauwerissa 2023 使用） |
| 憂鬱（GDS-15） | 問病人 | 中（約 5 分鐘） | 選擇性；急性住院時憂鬱分數可能受疾病影響 |

---

## 5. 長官可能會問

**Q：哪個因素是「直接原因」？**
目前沒有研究能證明。證據最一致的是年齡、糖尿病、BMI 低；透析中肌肉分解是機轉證據，不是臨床因果證明。

**Q：為什麼透析年資要分組，不當連續數字？**
Mondini 2025 顯示剛開始透析和透析很久的人風險都較高，中間反而低（U 形）。當直線分析會把兩端效果互相抵消，看起來像「沒關係」。

**Q：磷高是保護因子，要不要讓病人多吃磷？**
不是。磷高在這裡代表「吃得比較多、營養較好」，是營養狀態的替代指標，不是治療目標。

**Q：這些結果對病房有什麼用？**
可以列出「高風險透析長者」：≥75 歲、有糖尿病、BMI 低、剛開始透析或透析很久、平常不運動。這類病人入院時優先做肌少症評估，並及早照會營養師與復健。

---

## 參考文獻（DOI 皆經 PubMed 核對）

1. Jin K, Li X, Ma Y, Yang D, et al. Risk factors associated with sarcopenia in patients with chronic kidney disease: a systematic review and meta-analysis. *J Cachexia Sarcopenia Muscle* 2026;17(1):e70166. [doi:10.1002/jcsm.70166](https://doi.org/10.1002/jcsm.70166)
2. Zhang Y, Zhang Z, Cao Z, Bai X, et al. Clinical and novel insights into risk factors for sarcopenia in dialysis patients: a systematic review and meta-analysis. *BMC Musculoskelet Disord* 2025;26(1):58. [doi:10.1186/s12891-025-08317-4](https://doi.org/10.1186/s12891-025-08317-4)
3. Leng YJ, Wang GR, Xie RN, Jiang X, et al. Risk prediction models for sarcopenia in dialysis patients: a systematic review. *J Ren Nutr* 2025;35(1):146-155. [doi:10.1053/j.jrn.2024.05.009](https://doi.org/10.1053/j.jrn.2024.05.009)
4. Hou Z, Li X, Yang L, Liu T, et al. Prediction models for sarcopenia risk in dialysis patients: a systematic review and critical appraisal. *Aging Clin Exp Res* 2025;37(1):18. [doi:10.1007/s40520-024-02911-7](https://doi.org/10.1007/s40520-024-02911-7)
5. Zhang L, Wang F, Tashiro S, Liu PJ, et al. Nutritional and exercise interventions for muscle status in hemodialysis patients: a systematic review and network meta-analysis. *Clin Nutr* 2025;53:35-48. [doi:10.1016/j.clnu.2025.08.005](https://doi.org/10.1016/j.clnu.2025.08.005)
6. Mondini DR, Duarte MP, Silva MZC, Disessa HS, et al. Dialysis vintage is partially associated with sarcopenia in patients on hemodialysis. *Blood Purif* 2025;54(6):357-363. [doi:10.1159/000545258](https://doi.org/10.1159/000545258)
7. Hori M, Takahashi H, Kondo C, Hayashi F, et al. Association between serum 25-hydroxyvitamin D levels and sarcopenia in patients undergoing chronic haemodialysis. *Am J Nephrol* 2024;55(3):399-405. [doi:10.1159/000536582](https://doi.org/10.1159/000536582)
8. Wang L, Xue C, Zhu B, Zhou F, et al. Serum 25-hydroxyvitamin D levels and longitudinal changes in muscle mass and function in peritoneal dialysis patients: a prospective cohort study. *J Nutr Sci Vitaminol* 2026;72(1):1-8. [doi:10.3177/jnsv.72.1](https://doi.org/10.3177/jnsv.72.1)
9. Yuenyongchaiwat K, Jongritthiporn S, Somsamarn K, Sukkho O, et al. Depression and low physical activity are related to sarcopenia in hemodialysis: a single-center study. *PeerJ* 2021;9:e11695. [doi:10.7717/peerj.11695](https://doi.org/10.7717/peerj.11695)
10. Jauwerissa R, Marbun MBH, Nugroho P, Rinaldi I, et al. Factors associated with sarcopenia in maintenance hemodialysis patients: a cross-sectional study. *Acta Med Indones* 2023;55(1):26-32. PMID 36999268（PubMed 無 DOI）
11. Massini G, Caldiroli L, et al. Nutritional strategies to prevent muscle loss and sarcopenia in chronic kidney disease: what do we currently know? *Nutrients* 2023;15(14):3107. [doi:10.3390/nu15143107](https://doi.org/10.3390/nu15143107)
12. Raj DS, Adeniyi O, Dominic EA, Boivin MA, et al. Amino acid repletion does not decrease muscle protein catabolism during hemodialysis. *Am J Physiol Endocrinol Metab* 2007;292(6):E1534-42. [doi:10.1152/ajpendo.00599.2006](https://doi.org/10.1152/ajpendo.00599.2006)
13. Moorthi RN, Fadel WF, Cranor A, Hindi J, et al. Mobility impairment in patients new to dialysis. *Am J Nephrol* 2020;51(9):705-714. [doi:10.1159/000509225](https://doi.org/10.1159/000509225)
14. Ishida Y, Maeda K, Nonogaki T, Shimizu A, et al. *J Nutr Health Aging* 2020;24(10):1053-1060. [doi:10.1007/s12603-020-1462-9](https://doi.org/10.1007/s12603-020-1462-9)

## TODO

- [ ] Kt/V、PTH 與肌少症：再查一次，或請腎臟科醫師提供文獻
- [ ] 確認透析室常規檢驗是否有 HCO₃⁻、iPTH、25(OH)D 及檢驗頻率
- [ ] Jin 2026 全文：確認血液透析次群組各因素的 OR 數值（摘要只寫方向）
