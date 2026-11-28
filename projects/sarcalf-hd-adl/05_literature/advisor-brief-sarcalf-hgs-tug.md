# 給指導老師的說帖：為什麼用「SARC-CalF ＋ 握力 ＋ TUG」

**研究：** 高齡血液透析病人入院時肌少症風險與住院相關失能（HAD）之前瞻性世代研究
**日期：** 2026-11-28　｜　文獻 DOI 皆經 PubMed 核對，詳細比較見 [`sarcopenia-tools-comparison.md`](sarcopenia-tools-comparison.md)

---

## 一句話

> 沒有任何一項工具完全不受干擾。我們的做法是：**用三個測量不同面向、干擾來源也不同的工具互相補位，再用標準化流程和統計校正把已知干擾降到最低**，並且事先說好怎麼處理做不到的病人。

---

## 1. 三個工具各管一塊，不重複

| 工具 | 測什麼 | 性質 | 為什麼需要它 |
|---|---|---|---|
| **SARC-CalF** | 入院**前**的自覺功能（5 題）＋肌肉量替代指標（小腿圍） | 問卷＋客觀測量 | 唯一能回溯「生病前」功能的工具；AWGS 2019 指定的醫院篩檢工具之一（Chen 2020） |
| **握力** | 上肢肌力 | 客觀、坐在床上即可 | AWGS 2019 肌少症判定的必備項目；急性住院 >75 歲長者也做得到（Ramírez-Vélez 2021） |
| **TUG** | 起身、行走、轉身、坐下的整體活動能力 | 客觀、計時 | 最接近日常生活動作；原始研究與巴氏量表相關 r = −0.78（Podsiadlo 1991）；韓國 39,519 人世代研究，TUG ≥10 秒者日後失能風險 aHR 1.65（Lee 2020） |

**重點：三者的干擾來源彼此不同。** 水腫影響小腿圍，但不影響握力；瘻管手影響握力，但不影響 TUG；SARC-F 的自評偏差，不影響握力與 TUG。單一工具出錯時，另外兩項仍然站得住，這就是三角驗證（triangulation）。

---

## 2. 信度：護理師量出來的數字可靠嗎？

| 工具 | 信度證據 |
|---|---|
| TUG | **血液透析病人**再測信度 ICC ≥0.90，最小可偵測變化 2.9 秒（Ortega-Pérez de Villar 2018）；**由護理師施測**，施測者間 ICC 0.995、同一施測者 ICC 0.962（Sancar 2024，社區長者） |
| 握力 | 系統性回顧評為有效且可信（Mijnarends 2013） |
| SARC-F | 施測者間信度好到極好、再測信度中到好（Voelker 2021） |
| 小腿圍 | 與 DXA 肌肉量相關 r = 0.69–0.81（Kawakami 2015）；本研究會在收案前自行做施測者 ICC（目標 ≥0.90） |

---

## 3. 已知干擾因素與對應控制

| 干擾因素 | 影響哪個工具 | 研究設計上的控制 | 統計上的處理 |
|---|---|---|---|
| **水腫／體液過多** | 小腿圍偏大 → 漏抓 | 固定在透析**後**量；記錄下肢水腫分級 | 敏感度分析：排除水腫 ≥2+ 再分析一次；參考透析族群切點（Chen Y 2026 建議 29 cm） |
| **動靜脈瘻管** | 握力 | 一律量**非瘻管側**，坐姿、手肘 90 度，量 3 次取最大值 | 記錄測量側別 |
| **透析前後疲倦** | 握力、TUG | 統一在透析後隔天或非透析日施測，記錄距上次透析的時間 | 納入共變項 |
| **譫妄／認知障礙** | SARC-F 自評、TUG 聽懂指令 | 施測前用 CAM 篩譫妄；陽性者 SARC-F 改由主要照顧者回答 | 校正譫妄；排除譫妄者做敏感度分析 |
| **急性疾病嚴重度** | 三者都會變差 | 記錄入院診斷、Charlson 共病指數、白蛋白、CRP | 多變項迴歸校正 |
| **入院時無法下床** | TUG 做不到 | 不當缺值：記為「無法完成」（最差等級）；入院 72 小時內病況穩定時再嘗試一次 | 依 TUG 分 3 級（<12 秒／≥12 秒／無法完成）；另做多重插補敏感度分析 |
| **輔具使用** | TUG | 允許使用平常的輔具並記錄種類 | 共變項 |
| **施測者差異、器材差異** | 全部 | 統一 SOP、同一型號握力器、收案前訓練＋ICC 測試 | 報告 ICC |

---

## 4. 老師可能的反對理由與回應

**Q1：SARC-CalF 敏感度只有 5 成，篩不準。**
對，整合分析敏感度 53.3%、特異度 87.3%（Kim EJ 2025）。所以我們**不單靠它**，再加握力與 TUG 兩項客觀測量補足。而且本研究的結果變項是「住院失能」不是「肌少症診斷」，我們評估的是預測力，會直接比較三種工具和組合的 AUC。

**Q2：SARC-F 是自評，主觀。**
SARC-F 的 5 題問的是「入院前」的狀況，這正是入院當下無法客觀測量的資訊。主觀的部分由小腿圍、握力、TUG 三項客觀測量平衡；譫妄者改由照顧者代答。

**Q3：透析病人水腫，小腿圍不準。**
同意，這是真的限制。處理方式見上表：固定透析後量、記錄水腫分級、做排除水腫的敏感度分析。這個限制我們會在論文中主動寫出來。

**Q4：急診入院的病人很多不能走，TUG 做不了。**
這是預期中的事。「無法完成 TUG」本身就是最強的高風險訊號，我們把它當成一個等級，不當成缺值丟掉，避免只分析比較健康的病人造成選擇性偏差。

**Q5：TUG 預測跌倒的準確度不好，為什麼要用？**
沒錯，系統性回顧指出 TUG 預測**未來跌倒**的能力有限（Beauchet 2011），在醫院場域也沒有一項表現測驗能準確辨識跌倒（Gafner 2021）。但我們的結果變項是**日常生活功能下降**，不是跌倒。TUG 與巴氏量表高度相關（Podsiadlo 1991），而且能預測日後失能（Lee 2020），這才是我們用它的理由。

**Q6：為什麼不直接照 AWGS 2019 做完整診斷？**
完整診斷需要 BIA 或 DXA 測肌肉量。如果醫院能借到床邊 BIA，我們可以在透析後加量一次，作為次要分析。主要分析用三項床邊工具，是因為目標是發展**病房護理師做得到**的流程。

**Q7：三項加起來會不會太花時間？**
SARC-CalF 3 分鐘＋握力 2 分鐘＋TUG 1–2 分鐘，合計 **<10 分鐘**；器材只有皮尺、握力器、碼錶和一張有扶手的椅子。

**Q8：只是把工具疊在一起，有什麼新意？**
目前 PubMed 上沒有研究在**住院中的透析長者**比較這三種工具預測住院失能的能力。我們會報告：(1) 各工具單獨的 AUC；(2) 組合後增加的預測力（AUC 差異、NRI）；(3) 哪一個組合最簡單又夠用。這是可以直接改變臨床流程的結果。

---

## 5. 我們不會宣稱的事（誠實面對限制）

- 不宣稱任何工具「不受干擾」。我們宣稱的是：已知干擾都已辨識出來、事先寫進計畫，而且有對應的控制方法。
- SARC-CalF、握力、TUG 都不是肌少症的正式診斷；論文會寫成「肌少症風險」與「肌力、活動能力受損」。
- 單一醫院的研究，結果需要外部驗證。

---

## 參考文獻

1. Chen LK, et al. *J Am Med Dir Assoc* 2020;21:300-307.e2. [doi:10.1016/j.jamda.2019.12.012](https://doi.org/10.1016/j.jamda.2019.12.012)
2. Barbosa-Silva TG, et al. Enhancing SARC-F (SARC-CalF 原始研究). *J Am Med Dir Assoc* 2016;17:1136-41. [doi:10.1016/j.jamda.2016.08.004](https://doi.org/10.1016/j.jamda.2016.08.004)
3. Kim EJ, et al. *Gerontologist* 2025;65(12):gnaf258. [doi:10.1093/geront/gnaf258](https://doi.org/10.1093/geront/gnaf258)
4. Voelker SN, et al. *J Am Med Dir Assoc* 2021;22:1864-76.e16. [doi:10.1016/j.jamda.2021.05.011](https://doi.org/10.1016/j.jamda.2021.05.011)
5. Kawakami R, et al. *Geriatr Gerontol Int* 2015;15:969-76. [doi:10.1111/ggi.12377](https://doi.org/10.1111/ggi.12377)
6. Chen Y, et al. *BMC Musculoskelet Disord* 2026;27(1). [doi:10.1186/s12891-026-10448-1](https://doi.org/10.1186/s12891-026-10448-1)
7. Mijnarends DM, et al. *J Am Med Dir Assoc* 2013;14:170-8. [doi:10.1016/j.jamda.2012.10.009](https://doi.org/10.1016/j.jamda.2012.10.009)
8. Ramírez-Vélez R, et al. *Rejuvenation Res* 2021;24:213-9. [doi:10.1089/rej.2020.2344](https://doi.org/10.1089/rej.2020.2344)
9. Podsiadlo D, Richardson S. The timed "Up & Go". *J Am Geriatr Soc* 1991;39:142-8. [doi:10.1111/j.1532-5415.1991.tb01616.x](https://doi.org/10.1111/j.1532-5415.1991.tb01616.x)
10. Ortega-Pérez de Villar L, et al. TUG/SPPB test-retest reliability in hemodialysis. *PLoS One* 2018;13:e0201035. [doi:10.1371/journal.pone.0201035](https://doi.org/10.1371/journal.pone.0201035)
11. Sancar B, et al. TUG and sit-to-stand reliability among nurses. *Int J Older People Nurs* 2024;19:e12649. [doi:10.1111/opn.12649](https://doi.org/10.1111/opn.12649)
12. Lee JE, et al. TUG and subsequent functional dependency. *J Korean Med Sci* 2020;35:e25. [doi:10.3346/jkms.2020.35.e25](https://doi.org/10.3346/jkms.2020.35.e25)
13. Beauchet O, et al. TUG and risk of falls: systematic review. *J Nutr Health Aging* 2011;15:933-8. [doi:10.1007/s12603-011-0062-0](https://doi.org/10.1007/s12603-011-0062-0)
14. Gafner SC, et al. Reliability and diagnostic accuracy of performance tests relative to fall history: systematic review. *Clin Interv Aging* 2021;16:1591-1616. [doi:10.2147/CIA.S322506](https://doi.org/10.2147/CIA.S322506)
15. Anding-Rost K, et al. Exercise during hemodialysis (TUG 改善 1.1 秒). *NEJM Evid* 2023;2(9):EVIDoa2300057. [doi:10.1056/EVIDoa2300057](https://doi.org/10.1056/EVIDoa2300057)
16. Chou SJ, et al. TUG among hospitalized older adults with fall risk（台北榮總）. *Arch Gerontol Geriatr* 2023;107:104918. [doi:10.1016/j.archger.2022.104918](https://doi.org/10.1016/j.archger.2022.104918)
