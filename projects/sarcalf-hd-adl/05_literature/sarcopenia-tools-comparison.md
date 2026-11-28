# 肌少症篩檢與檢測工具信效度比較（SARC-CalF 以外）

**建立日期：** 2026-11-28　｜　**資料來源：** PubMed 檢索（每筆 DOI 皆由 PubMed 記錄核對，未在 PubMed 找到的數值一律標 `TODO`）
**配套檔案：** [`sarcopenia-tools.bib`](sarcopenia-tools.bib)（可直接匯入 Zotero）

---

## 先看結論（給忙碌的長官）

1. **SARC-CalF 只是「篩檢」**，不能當診斷。依 AWGS 2019，醫院內要確診肌少症需要「肌力或體能表現低」＋「肌肉量低」。
2. **病房最值得加的一項：握力**。一台握力器、1–2 分鐘、護理師可執行、信效度好，在急性住院長者也做得到。
3. **透析病人的特殊陷阱**：SARC-F 單獨用在透析病人表現很差（墨西哥研究 AUC 只有 0.40）；小腿圍會被水腫干擾；BIA 要在透析後量；握力要量「沒有瘻管的那隻手」。
4. **建議病房組合：「SARC-CalF（入院）＋握力（入院 48 小時內）」**，能站的病人在出院前加做「五次起立」。若醫院有床邊 BIA，透析後量一次肌肉量即可完成 AWGS 2019 正式診斷。

---

## 一、AWGS 2019 醫院內流程（我們的「標準答案」）

> 來源：Chen LK, et al. *J Am Med Dir Assoc* 2020;21:300-307.e2. [doi:10.1016/j.jamda.2019.12.012](https://doi.org/10.1016/j.jamda.2019.12.012)

```
第 1 步 找出高風險（case finding）
   小腿圍  男 <34 cm、女 <33 cm
   或 SARC-F ≥4
   或 SARC-CalF ≥11
        ↓
第 2 步 評估肌力／體能
   握力       男 <28 kg、女 <18 kg
   6 公尺步速 <1.0 m/s
   五次起立   ≥12 秒
   SPPB      ≤9 分
        ↓
第 3 步 測肌肉量（醫院內確診必做）
   DXA  男 <7.0、女 <5.4 kg/m²
   BIA  男 <7.0、女 <5.7 kg/m²
        ↓
判讀：肌肉量低 ＋ 肌力低 或 體能低 → 肌少症
      三項都低 → 嚴重肌少症
```

歐洲版（EWGSOP2）以「肌力低」為核心，肌肉量用來確診，體能差代表嚴重度；切點是歐美人數值，**台灣研究請用 AWGS 2019**。
> Cruz-Jentoft AJ, et al. *Age Ageing* 2019;48:16-31. [doi:10.1093/ageing/afy169](https://doi.org/10.1093/ageing/afy169)

---

## 二、工具比較總表

**表格怎麼看：** 「敏感度」＝真的有肌少症的人，被工具抓出來的比例（高＝少漏抓）；「特異度」＝沒有肌少症的人，被正確排除的比例（高＝少誤抓）；「AUC」＝整體辨別力，0.5 等於丟銅板，0.7–0.8 尚可，0.8–0.9 好，>0.9 很好；「ICC」＝重複測量的一致性，>0.75 好，>0.90 很好。

### A. 篩檢工具（只能篩，不能診斷）

| 工具 | 內容 | AWGS 2019 切點 | 準確度（整合分析為主） | 信度 | 病房可行性 | 透析／住院證據 |
|---|---|---|---|---|---|---|
| **SARC-F** | 5 題問卷（肌力、行走、起身、爬樓梯、跌倒） | ≥4 | 敏感度低 28.9–55.3%、特異度 68.9–88.9%（29 篇，Voelker 2021）；依 AWGS 整合敏感度 27%、特異度 91%（Lu 2021） | 施測者間信度「好到極好」、再測信度「中到好」（Voelker 2021） | ⭐⭐⭐ 2 分鐘、免器材 | **透析：表現不穩。** 義大利 104 位透析病人敏感度 60%、特異度 93.6%（D'Alessandro 2026）；墨西哥 94 位血液透析病人 AUC 0.40、敏感度 13%（Dehesa-Lopez 2025）。腹膜透析 AUC 0.587–0.625（Lin YL 2022）。**不建議單獨使用** |
| **小腿圍（CC）** | 皮尺量小腿最粗處 | 男 <34、女 <33 cm | 與 DXA 肌肉量相關 r=0.69–0.81；男敏感度 88%／特異度 91%、女 76%／73%（Kawakami 2015）；泰國 2,455 人 AUC 男 0.897、女 0.878（Vanitcharoenkul 2024）；台灣社區研究敏感度 80%（SARC-F 只有 8%）（Tseng 2025） | `TODO`：本次未檢索到小腿圍專門的 ICC 整合研究；本研究 SOP 已規劃施測者 ICC ≥0.90 自行驗證 | ⭐⭐⭐ 1 分鐘、一條皮尺 | **透析：** 維持性血液透析 AUC 0.771，最佳切點降到 29 cm（Chen Y 2026，單中心探索性）；腹膜透析 AUC 0.652–0.813（Lin YL 2022）。**住院：** 中風住院復健長者 AUC 0.873（Supasirimontri 2026）；衰弱住院長者小腿圍可預測院內與 90 天死亡（Canonico 2024）。⚠️ 水腫會讓數值變大而漏抓 |
| **SARC-CalF**（現用） | SARC-F ＋ 小腿圍 | ≥11 | 18 篇整合：敏感度 53.3%、特異度 87.3%、AUC 0.78（Kim EJ 2025） | 同 SARC-F ＋ 小腿圍 | ⭐⭐⭐ 3 分鐘 | 透析偵測肌力不足敏感度 70%（SARC-F 30%）（Duarte 2022）；中風住院 AUC 0.832（Supasirimontri 2026） |
| **Ishii 分數** | 年齡＋握力＋小腿圍代入公式 | 原始研究：男 ≥105、女 ≥120 分（`TODO`：切點與公式係數請對照 Ishii 2014 原文表格再引用） | 原始研究 AUC 男 0.939、女 0.909（Ishii 2014）；42 篇整合：敏感度 79%、特異度 85%，陰性概似比 0.25 為所有工具最好（Huang 2023）；中國長者整合研究也推薦（Qian 2024） | `TODO`（組成項目握力、小腿圍各自信度佳，但分數整體 ICC 未檢索到） | ⭐⭐ 需握力器＋計算（可做成 Excel 自動算） | **住院／機構：** 護理之家嚴重肌少症敏感度 89.6%、陰性預測值 0.94，優於 SARC-F 與 SARC-CalF（Zhu 2022）。**透析：`TODO`** 本次未檢索到透析族群驗證 |
| **MSRA-7／MSRA-5** | 7 題／5 題（年齡、活動量、住院次數、體重減輕、飲食） | MSRA-7 ≤30、MSRA-5 ≤45 | 原始研究 AUC 0.786／0.789，敏感度 80.4%、特異度 50.5%／60.4%（Rossi 2017）；整合分析敏感度 82%，所有工具最高（Huang 2023） | `TODO` | ⭐⭐⭐ 問卷 | **住院：** 中風住院 AUC 只有 0.641／0.626（Supasirimontri 2026）；護理之家 AUC 0.681–0.767，不如 SARC-CalF（Yang 2019）。**透析：`TODO`**。特異度低、容易誤抓 |

### B. 肌力（AWGS 2019 第 2 步）

| 工具 | 切點 | 效度 | 信度 | 病房可行性 | 透析／住院證據 |
|---|---|---|---|---|---|
| **握力** | 男 <28 kg、女 <18 kg | 系統性回顧認定握力器是「有效且可信」的肌力測量（Mijnarends 2013）；台灣社區研究「小腿圍＋握力」是 12 種組合中最佳路徑，表現接近完整 AWGS 流程（Tseng 2025） | 系統性回顧評為有效且可信（Mijnarends 2013）；`TODO`：具體 ICC 數值本次未從 PubMed 摘要取得，引用前請查全文 | ⭐⭐⭐ 1–2 分鐘、坐在床上即可；需握力器（約數千元） | **急性住院 >75 歲（平均 87 歲）：** 與標準肌力測試相關 r=0.534–0.725，偵測行動受限的陽性預測值 87%（Ramírez-Vélez 2021）。**透析：** ⚠️ 量**沒有動靜脈瘻管**那一側；握力不足與 SARC-CalF 明顯相關（Duarte 2022） |
| **五次起立** | ≥12 秒 | 同時反映下肢肌力與體能 | `TODO`（未檢索到住院族群 ICC） | ⭐⭐ 需能自行站立；急性期常做不到 | 透析研究常用（Duarte 2022），住院急性期有「做不到」的地板效應 |

### C. 體能表現（AWGS 2019 第 2 步，也用來判斷嚴重度）

| 工具 | 切點 | 效度 | 信度 | 病房可行性 | 透析／住院證據 |
|---|---|---|---|---|---|
| **6 公尺步速** | <1.0 m/s | 4 公尺步速的反應度評為足夠（Exter 2024，社區長者；AWGS 用 6 公尺，原理相同） | 4 公尺步速信度評為「足夠」（中到好證據品質）（Exter 2024） | ⭐ 需 6 公尺走道、病人能走；急性期多數做不到 | **CKD／透析：** 17 篇世代研究，步速慢死亡風險 RR 2.14；每快 0.1 m/s 死亡風險降 25.7%（Zhang F 2025，高確定性證據） |
| **SPPB** | ≤9 分 | 綜合平衡、步速、起立；整體效度好（Freiberger 2012） | ICC 0.82–0.92（10 篇，Kameniar 2024） | ⭐ 約 10–15 分鐘、需空間與訓練；失智者難施測、對變化不敏感（Kameniar 2024） | 急性住院長者以 SPPB ≤7 定義行動受限（Ramírez-Vélez 2021）；適合**出院前**評估，不適合急診入院當下 |
| **TUG（起立行走測試）** | AWGS 2019 未列為診斷切點；常用 ≥12 秒（Hendriks 2022 等）、韓國全國篩檢用 ≥10 秒（Lee 2020） | 與巴氏量表 r = −0.78、與步速 r = −0.61（Podsiadlo 1991）；TUG ≥10 秒者日後失能 aHR 1.65（Lee 2020，39,519 人）；預測**未來跌倒**能力有限（Beauchet 2011；Gafner 2021） | **血液透析** ICC ≥0.90、MDC₉₀ 2.9 秒（Ortega-Pérez de Villar 2018）；**護理師施測** 施測者間 ICC 0.995（Sancar 2024） | ⭐⭐ 1–2 分鐘、有扶手椅＋3 公尺＋碼錶；需能站立 | 透析運動 RCT 中 TUG 有反應（−1.1 秒，Anding-Rost 2023）；台灣住院長者 TUG 越久跌倒風險越高（Chou 2023）。入院急性期常無法完成，建議「無法完成」記為最差等級 |

### D. 肌肉量（AWGS 2019 第 3 步，確診必做）

| 工具 | 切點 | 效度 | 信度 | 病房可行性 | 透析／住院證據 |
|---|---|---|---|---|---|
| **BIA（生物電阻）** | 男 <7.0、女 <5.7 kg/m² | 臨床常用替代 DXA（Mijnarends 2013） | 系統性回顧當時指出 BIA 信度資料不足（Mijnarends 2013） | ⭐⭐ 床邊型機器 1–2 分鐘；需設備 | **血液透析：** 台灣多頻 BIA（BCM）方程式以 DXA 驗證，依 AWGS 診斷敏感度 94.1%、特異度 98.8%（Lin TY 2021）。⚠️ 體液影響大，**統一在透析後量** |
| **DXA** | 男 <7.0、女 <5.4 kg/m² | 臨床參考標準之一 | 好 | ❌ 需送檢、有輻射、病房不可行 | 研究用參考標準 |

---

## 三、建議病房用哪個組合？

### 方案 A（建議，不增加太多人力）
| 時間點 | 做什麼 | 誰做 | 時間 |
|---|---|---|---|
| 入院護理評估 | SARC-CalF（已在計畫中） | 責任護理師 | 3 分鐘 |
| 入院 48 小時內、透析後 | 握力（非瘻管側，量 2–3 次取最大值） | 收案護理師 | 2 分鐘 |
| 出院前 | 五次起立（能站者）＋巴氏量表 | 收案護理師 | 3 分鐘 |

**好處：** 把 AWGS 2019 第 1、2 步都做到，可以判斷「可能肌少症」；全程 <10 分鐘、一條皮尺＋一台握力器。

### 方案 B（若醫院有床邊 BIA，研究等級更高）
方案 A ＋ 透析後量一次 BIA → 可以做 **AWGS 2019 正式診斷**，論文說服力更高。

### 對研究的加分

> **v0.2 註記**：研究已改為「透析 vs 非透析比較肌少症」，主要結果依 AWGS 2019（握力＋BIA＋五次起立）判定，下面這段針對舊版（預測住院失能）的建議僅供參考，現行設計見 `01_protocol/research-plan.md`。
在現有研究設計裡加「握力」當次要預測因子，就能多做一個分析：**比較 SARC-CalF、小腿圍、握力三者預測住院相關失能的 AUC**（DeLong test，已在分析計畫中）。這比只看 SARC-CalF 更有新意，也回答了「為什麼不直接量握力」這個審查委員一定會問的問題。

---

## 四、長官可能會問的問題（附回答）

| 問題 | 建議回答 |
|---|---|
| **SARC-CalF 敏感度只有 50% 左右，不就漏掉一半？** | 是，整合分析敏感度 53.3%（Kim EJ 2025）。所以我們不只用它，**加握力補強**；而且我們研究的終點是「住院失能」而非「肌少症診斷」，看的是預測力。 |
| **為什麼不用 SARC-F 就好？** | SARC-F 在透析病人表現很差，墨西哥研究 AUC 只有 0.40（Dehesa-Lopez 2025）；加小腿圍後敏感度從 30% 升到 70%（Duarte 2022）。 |
| **透析病人水腫，小腿圍準嗎？** | 這是真的限制。因應：固定在透析後量、記錄水腫程度、做敏感度分析；透析族群研究顯示最佳切點可能要降到 29 cm（Chen Y 2026），可在論文中探索。 |
| **為什麼不用 Ishii？好像比較準？** | Ishii 在整合分析表現很好（敏感度 79%、特異度 85%，Huang 2023），但需要握力器而且**尚無透析族群驗證**。好消息是：我們只要量了握力＋小腿圍＋年齡，Ishii 分數可以**事後直接算出來**，不用多做任何測量，可作為次要分析。 |
| **握力會不會被瘻管、急性病影響？** | 會，所以 SOP 規定量非瘻管側、病人坐姿、透析後、量 2–3 次取最大值；急性期數值偏低正是我們想抓的「高風險」。 |
| **為什麼不做 SPPB 或步速？** | 急診入院的透析長者很多下不了床，會有大量「做不到」的缺值。步速與死亡高度相關（Zhang F 2025），可列為出院前的次要評估。 |
| **護理師能做嗎？要訓練多久？** | 皮尺、問卷、握力器都是護理師可獨立執行的，訓練約 1 小時＋一致性測試（ICC ≥0.90）。 |
| **要花多少錢？** | 皮尺幾十元；握力器（電子式）約數千元，可向研究部或復健科借用。BIA 才需要較大經費，列為選配。 |

---

## 五、數據小教室（研究新手版）

用一個例子說明：病房 100 位透析長者，其中 40 位真的有肌少症。

| | 真的有肌少症（40 人） | 沒有肌少症（60 人） |
|---|---|---|
| 工具說「陽性」 | 21 人（抓對） | 8 人（誤抓） |
| 工具說「陰性」 | 19 人（漏抓） | 52 人（排除對） |

- **敏感度** = 21 ÷ 40 = 53%　→「有病的人被抓到的比例」（SARC-CalF 大概就是這個水準）
- **特異度** = 52 ÷ 60 = 87%　→「沒病的人被正確排除的比例」
- **陽性預測值（PPV）** = 21 ÷ 29 = 72%　→「說陽性的人真的有病的機率」
- **陰性預測值（NPV）** = 52 ÷ 71 = 73%　→「說陰性的人真的沒病的機率」
- **AUC**：把所有可能切點的敏感度、特異度畫成一條曲線，曲線下面積越接近 1 越好
- **ICC**：兩位護理師量同一位病人，數值有多一致；>0.90 代表可以放心換人量

**記憶口訣：** 篩檢工具要「高敏感、少漏抓」；確診工具要「高特異、少誤抓」。所以 AWGS 才設計成「先篩（第 1 步）再確認（第 2、3 步）」。

---

## 六、參考文獻（皆經 PubMed 核對 DOI）

**共識**
1. Chen LK, et al. Asian Working Group for Sarcopenia: 2019 consensus update. *J Am Med Dir Assoc* 2020;21(3):300-307.e2. [doi:10.1016/j.jamda.2019.12.012](https://doi.org/10.1016/j.jamda.2019.12.012)
2. Cruz-Jentoft AJ, et al. Sarcopenia: revised European consensus. *Age Ageing* 2019;48(1):16-31. [doi:10.1093/ageing/afy169](https://doi.org/10.1093/ageing/afy169)

**系統性回顧／整合分析**
3. Huang L, et al. Accuracy of screening instruments for sarcopenia: diagnostic SR & MA. *Age Ageing* 2023;52(8):afad152. [doi:10.1093/ageing/afad152](https://doi.org/10.1093/ageing/afad152)
4. Voelker SN, et al. Reliability and concurrent validity of the SARC-F and its modified versions. *J Am Med Dir Assoc* 2021;22(9):1864-1876.e16. [doi:10.1016/j.jamda.2021.05.011](https://doi.org/10.1016/j.jamda.2021.05.011)
5. Lu JL, et al. Screening accuracy of SARC-F for sarcopenia in the elderly. *J Nutr Health Aging* 2021;25(2):172-182. [doi:10.1007/s12603-020-1471-8](https://doi.org/10.1007/s12603-020-1471-8)
6. Kim EJ, et al. Diagnostic accuracy of the SARC-CalF in community-dwelling older adults. *Gerontologist* 2025;65(12):gnaf258. [doi:10.1093/geront/gnaf258](https://doi.org/10.1093/geront/gnaf258)
7. Qian S, et al. Accuracy of screening tools for sarcopenia in older Chinese adults. *Front Public Health* 2024;12:1310383. [doi:10.3389/fpubh.2024.1310383](https://doi.org/10.3389/fpubh.2024.1310383)
8. Lian R, et al. Validated tools for screening sarcopenia: a scoping review. *J Am Med Dir Assoc* 2023;24(11):1645-1654. [doi:10.1016/j.jamda.2023.06.036](https://doi.org/10.1016/j.jamda.2023.06.036)
9. Mijnarends DM, et al. Validity and reliability of tools to measure muscle mass, strength, and physical performance. *J Am Med Dir Assoc* 2013;14(3):170-178. [doi:10.1016/j.jamda.2012.10.009](https://doi.org/10.1016/j.jamda.2012.10.009)
10. Kameniar K, et al. Psychometric properties of the SPPB in older adults. *J Geriatr Phys Ther* 2024;47(1):43-54. [doi:10.1519/JPT.0000000000000337](https://doi.org/10.1519/JPT.0000000000000337)
11. Exter SH, et al. Psychometric properties of physical performance tests for sarcopenia. *Age Ageing* 2024;53(6):afae113. [doi:10.1093/ageing/afae113](https://doi.org/10.1093/ageing/afae113)
12. Freiberger E, et al. Performance-based physical function in older community-dwelling persons. *Age Ageing* 2012;41(6):712-721. [doi:10.1093/ageing/afs099](https://doi.org/10.1093/ageing/afs099)
13. Zhang F, et al. Gait speed and all-cause mortality in whole-spectrum CKD. *J Cachexia Sarcopenia Muscle* 2025;16(1):e13739. [doi:10.1002/jcsm.13739](https://doi.org/10.1002/jcsm.13739)

**工具原始研究**
14. Ishii S, et al. Development of a simple screening test for sarcopenia. *Geriatr Gerontol Int* 2014;14 Suppl 1:93-101. [doi:10.1111/ggi.12197](https://doi.org/10.1111/ggi.12197)
15. Kawakami R, et al. Calf circumference as a surrogate marker of muscle mass. *Geriatr Gerontol Int* 2015;15(8):969-976. [doi:10.1111/ggi.12377](https://doi.org/10.1111/ggi.12377)
16. Rossi AP, et al. The Mini Sarcopenia Risk Assessment (MSRA) questionnaire. *J Nutr Health Aging* 2017;21(6):743-749. [doi:10.1007/s12603-017-0921-4](https://doi.org/10.1007/s12603-017-0921-4)

**透析族群**
17. D'Alessandro C, et al. Accuracy of SARC-F test in adult dialysis patients. *J Nephrol* 2026;39(4):706-711. [doi:10.1093/joneph/aajaf072](https://doi.org/10.1093/joneph/aajaf072)（⚠️ PubMed 登錄的 DOI 前綴與一般 J Nephrol 不同，引用前請點連結確認可開啟）
18. Dehesa-Lopez E, et al. Performance of the SARC-F in ESRD patients on hemodialysis. *Cureus* 2025;17(11):e97705. [doi:10.7759/cureus.97705](https://doi.org/10.7759/cureus.97705)（Cureus 非 SSCI/SCIE，僅作補充）
19. Chen Y, et al. Phase angle and calf circumference in maintenance hemodialysis. *BMC Musculoskelet Disord* 2026;27(1). [doi:10.1186/s12891-026-10448-1](https://doi.org/10.1186/s12891-026-10448-1)
20. Lin YL, et al. SARC-F, calf circumference, and their combination in peritoneal dialysis. *Nutrients* 2022;14(5):923. [doi:10.3390/nu14050923](https://doi.org/10.3390/nu14050923)
21. Duarte MP, et al. SARC-F and SARC-CalF in hemodialysis patients. *Nutr Clin Pract* 2022;37(6):1356-1365. [doi:10.1002/ncp.10819](https://doi.org/10.1002/ncp.10819)
22. Lin TY, et al. Multifrequency bioimpedance equation for ASM in hemodialysis patients. *Clin Nutr* 2021;40(5):3288-3295. [doi:10.1016/j.clnu.2020.10.056](https://doi.org/10.1016/j.clnu.2020.10.056)

**住院／機構與亞洲族群**
23. Supasirimontri K, et al. Accuracy of sarcopenia screening tools among older adults with stroke in inpatient rehabilitation. *PLoS One* 2026;21(5):e0346732. [doi:10.1371/journal.pone.0346732](https://doi.org/10.1371/journal.pone.0346732)
24. Canonico S, et al. Calf circumference in frail hospitalized older adults. *Front Med* 2024;11:1439353. [doi:10.3389/fmed.2024.1439353](https://doi.org/10.3389/fmed.2024.1439353)
25. Ramírez-Vélez R, et al. Handgrip strength in acutely hospitalized oldest old. *Rejuvenation Res* 2021;24(3):213-219. [doi:10.1089/rej.2020.2344](https://doi.org/10.1089/rej.2020.2344)
26. Zhu L, et al. SARC-F, SARC-CalF, and Ishii test for severe sarcopenia in nursing homes. *J Nutr Health Aging* 2022;26(6):576-580. [doi:10.1007/s12603-022-1798-4](https://doi.org/10.1007/s12603-022-1798-4)
27. Yang M, et al. Comparison of four sarcopenia screening tools in nursing home residents. *Aging Clin Exp Res* 2019;31(10):1481-1489. [doi:10.1007/s40520-018-1083-x](https://doi.org/10.1007/s40520-018-1083-x)
28. Tseng TH, et al. Simplifying sarcopenia screening: community-based evaluation of screening combinations. *J Am Med Dir Assoc* 2025;26(8):105703. [doi:10.1016/j.jamda.2025.105703](https://doi.org/10.1016/j.jamda.2025.105703)
29. Vanitcharoenkul E, et al. SARC-F, SARC-CalF, and calf circumference in Thai older adults. *BMC Geriatr* 2024;24(1):1043. [doi:10.1186/s12877-024-05637-3](https://doi.org/10.1186/s12877-024-05637-3)

## 七、還沒補齊（TODO）

- [ ] 握力、五次起立在**住院長者**的 ICC 具體數值（需查全文或另搜 CINAHL）
- [ ] 小腿圍施測者間信度的整合研究
- [ ] Ishii 公式係數與切點：對照 Ishii 2014 原文表格
- [ ] Ishii 分數、MSRA 在**透析族群**的驗證（本次 PubMed 未找到，可能本身就是研究缺口）
- [ ] D'Alessandro 2026 的 DOI 連結是否可正常開啟
