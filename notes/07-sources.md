# 07　論文、專利與設備資料

[回首頁](../README.md) · 依問題分組，2026-12-12 整理

想追「先斷再補」，可以從 C 組開始，對照每篇第一次組裝後還剩什麼。想追「S 形斷口能不能多吃一點粒子」，直接看 E 組的三張專利圖。

## A　從排列到元件

- [DSA 材料、製程與應用綜述，Micromachines，2025](https://www.mdpi.com/2072-666X/16/6/667)　回看不同引導方法、EUV 修整、Intel 和 Sony 影像感測器案例。適合拿來找原始研究。
- [高精度圖案化與 EUV 時代的 DSA，MRS Communications](https://doi.org/10.1557/s43579-025-00841-7)　化學預圖案、缺陷、量測、選擇性移除和無機遮罩轉印。
- [Stanford、台積電、SRC，2009](https://www.src.org/newsroom/press-release/2009/69/)　以接觸孔和 CMOS 元件看早期整合。[IBM 團隊，Nature Electronics，2018](https://doi.org/10.1038/s41928-018-0147-4)則把問題推進到 7 nm 節點 FinFET。
- [Intel，SPIE，2026](https://doi.org/10.1117/12.3097502)　自對準溝槽接觸使用 DSA 留下硬遮罩。[台積電 US20260371697A1](https://patents.google.com/patent/US20260371697A1/en)可對照背面源／汲極接觸方向。
- [功能元件綜述](https://pmc.ncbi.nlm.nih.gov/articles/PMC7589734/)與[混合 DSA 圖案化磁記錄媒體](https://pubmed.ncbi.nlm.nih.gov/25380228/)　比較同樣規則的圖案，在不同用途下如何安排位置參照。
- [OLED 水平躍遷偶極取向](https://doi.org/10.1002/adma.202100677)　對應分子朝向與出光。[含金屬 BCP 製作高深寬比線柵偏光片](https://pubmed.ncbi.nlm.nih.gov/24123385/)與[奈米轉印製作線柵](https://doi.org/10.1186/1556-276X-7-351)分別對應母結構生成與複製。

## B　粗線倍增、全線修整與缺陷動力學

- [imec，18 nm 週期線空圖案](https://www.imec-int.com/en/press/imec-demonstrates-18nm-pitch-linespace-patterning-high-chi-directed-self-assembly-process)　193 nm 浸潤式微影、90 nm 引導週期、五倍密度、60 秒自組裝，並轉印至 SiN。原文把最佳條件觀察和後續缺陷量測分開寫。
- [Material and process optimization for EUV pattern rectification by DSA，SPIE，2024](https://doi.org/10.1117/12.3010817) · [imec 全文](https://imec-publications.be/server/api/core/bitstreams/449c2902-6995-4c9e-ad9b-29fc7af337c7/content)　查約 60% 劑量降幅時，連同圖形種類、材料與量測面積一起看。
- [Lander Verstraete，KU Leuven 研究摘要](https://research.kuleuven.be/portal/en/project/3E200688)　比較 1× 和 3× 引導、膜厚、退火溫度、人造 EUV 缺陷修復，另記載簡化流程把轉印前五步減到三步。第二層保留受損 BCP 的情況還要另測。
- [Hur 等，Molecular pathways for defect annihilation，2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4655562/)與[層狀薄膜缺陷消除路徑，ACS Nano，2018](https://doi.org/10.1021/acsnano.8b04202)　看橋怎麼生成和消失、哪些中間狀態需要跨越能障。可用來想「先斷」究竟跳過哪一步。
- [剪切配合溶劑消除缺陷](https://pubmed.ncbi.nlm.nih.gov/31214653/)與[加速溶劑溶脹](https://pmc.ncbi.nlm.nih.gov/articles/PMC12074153/)　分別對照外場輔助和退火時間。後者的頸狀缺陷觀察來自圓柱相。

## C　第一次組裝後，第二次接手什麼？

| 來源 | 值得對照的步驟 |
| --- | --- |
| [可微影 BCP 的選區控制，2009](https://doi.org/10.1021/nn900343u) | 曝光固定區域與後續溶劑退火的先後關係 |
| [IBM，US20140273476A1](https://patents.google.com/patent/US20140273476A1/en) | 摘要直接寫到洗掉第一次組裝結構，再塗第二層。對照保留實體第一層的差別 |
| [US20150210812A1](https://patents.google.com/patent/US20150210812A1/en) · [US9207531B2](https://patents.google.com/patent/US9207531B2/en) | 原對話追查的減缺陷與圖案形成專利。閱讀時標出先曝光、先分相和選擇性移除各發生在哪一層 |
| [台積電，US20160336186A1](https://patents.google.com/patent/US20160336186A1/en) | 多階段 DSA 之間如何建立下一輪引導，可對照兩套材料的分工 |
| [Self-Registered Self-Assembly，2017](https://doi.org/10.1021/acsnano.7b03284) | 混合膜中的成分在基板留下與第一輪對應的接枝圖形，移去混合膜，後續厚膜得到逐線參照 |
| [US10059820B2](https://patents.google.com/patent/US10059820B2/en) | 地形和化學引導如何合併，適合對照保留哪一種記憶 |
| [Priming self-assembly pathways by stacking block copolymers，2022](https://doi.org/10.1038/s41467-022-34729-0) | 刮塗堆疊控制初始分布，後續組裝受起始狀態影響。重點是塗布時和退火時的互混程度 |
| [Shang 等，2026](https://doi.org/10.1021/acsapm.6c00868) | 理論分析模板作用沿膜厚衰減與缺陷演化，適合拿來問下層的引導能傳多遠 |
| [Applied Materials，US20260211330A1](https://patents.google.com/patent/US20260211330A1/en) | 先曝光光阻，用曝光區與未曝光區的化學差異引導 BCP，選擇性移除後轉印。和中途照第一層 BCP 的順序不同 |

## D　光照、力和局部失序

- [PMMA 的 EUV 微影表現](https://pmc.ncbi.nlm.nih.gov/articles/PMC8979033/) · [主鏈斷裂型光阻的分子量與溶解動力學](https://www.jstage.jst.go.jp/article/photopolymer/35/1/35_1/_article)　曝光後分子量下降，到形成可看到的缺口，中間還有溶解與移除。
- [光響應 BCP 的取向過程](https://pubmed.ncbi.nlm.nih.gov/26119976/) · [光開關高分子與微影研究，KIT](https://publikationen.bibliothek.kit.edu/1000177015/156659909)　對照液晶基團、鏈長、分子架構與可切換性。
- [液晶嵌段寡聚物的光致有序／無序轉換](https://pubmed.ncbi.nlm.nih.gov/34962798/) · [離子液體中的可逆轉換](https://pubmed.ncbi.nlm.nih.gov/35651143/)　可以用來想局部暫時失序的版本，兩篇使用的材料環境不同。
- [Hyper NA 系統研究](https://doi.org/10.1117/1.JMM.25.4.041807)　光學側的延伸閱讀。樣品內吸收軸與相區方向的關係仍要回到材料確認。
- [矽光柵的光致變化](https://pubmed.ncbi.nlm.nih.gov/40798317/) · [TiN 奈米線的電漿子加熱、熱電響應及熱輻射](https://doi.org/10.1063/5.0276431)　原對話中的線寬與縮頸類比，兩者的材料光學性質和純 BCP 相差很大。
- [光控制的機械化學斷鏈](https://doi.org/10.1038/s41467-018-05996-7) · [BCP 中偏離鏈中心的力敏基團活化](https://pubmed.ncbi.nlm.nih.gov/36394518/)　前者看光與力的耦合，後者看受力基團所在的位置。
- [Defect melting，Nano Letters，2015](https://doi.org/10.1021/nl5042935) · [毫秒級光熱梯度排列，ACS Nano，2015](https://pubmed.ncbi.nlm.nih.gov/25763534/)　客體分支分別借了局部鬆動和快速移動熱區的想法。局部通過熱區的時間與整片處理時間要分開。
- [Qiao、Vega、Schmid，2026 預印本](https://arxiv.org/abs/2608.30981)　粒子尺寸與表面性質會改變位錯對的形成能。模型中均質粒子可穩定位錯，平衡型 Janus 粒子則可能提高形成能。這是「富集後反而留住缺陷」的具體反例。

## E　斜入射、方向性與遮蔽

| 類別 | 來源 | 回看位置 |
| --- | --- | --- |
| 斜向植入＋選擇性蝕刻 | [Varian，US10937663B2](https://patents.justia.com/patent/10937663) | 圖 1 至 3、橋的高度和 180° 翻向 |
| 中性活性粒子 | [WO2023220299A1](https://patents.google.com/patent/WO2023220299A1/en) | 圖 8A 起，氧自由基的角度分布與橋側面 |
| 定向側壁沉積 | [TEL，US20260082879A1](https://patents.google.com/patent/US20260082879A1/en) | 圖 6，方位角 618、傾角 613、附加束流 617 |
| 斜入射旋轉載台 | [Pattern Fabrication by Oblique Incident Ion-beam Etching，1978](https://www.jstage.jst.go.jp/article/jvsj1958/21/11/21_11_392/_article/-char/en) | 旋轉、遮蔽、側壁輪廓 |
| 離子植入 | [SPIE，2011](https://doi.org/10.1117/12.879359) | EUV 光阻線寬粗糙度改善 |
| 定向離子束 | [Jambaldinni 等，SPIE，2025](https://doi.org/10.1117/12.3051506) | 邏輯圖案與粗糙度 |
| 氣體團簇束 | [Roy 等，SPIE，2025](https://doi.org/10.1117/12.3051069) | 單次 EUV 曝光後的線端間距，題目指向小於 15 nm 的 T2T |
| 設備與路線圖 | [Applied Materials 簡報](https://ir.appliedmaterials.com/static-files/b4b5c63e-ac31-461e-a9ed-b37e7f2ccd12) · [IEEE IRDS 2024 微影章](https://irds.ieee.org/images/files/pdf/2024/2024IRDS_LITHO.pdf) | 圖形修整在製程中的位置 |

專利圖能看清楚設想的幾何條件，論文則各自測了特定材料和目標。回到[100 條線的例子](04-geometry.md)，最有用的對照組會是等高、等寬、平緩錯移，並分開量中央與邊緣。

## F　產能怎麼讀

- [ASML 載台與量測原理](https://www.asml.com/en/technology/lithography-principles/mechanics-and-mechatronics)　解釋兩片晶圓的量測和曝光怎麼重疊。
- [ASML 2024 Investor Day，第 29 頁](https://www.sec.gov/Archives/edgar/data/937966/000093796624000026/exhibit994.htm)　NXE:3800E 的匹配套刻、每小時片數和劑量註腳。這裡採用明確標了條件的歷史規格，讓[工程算例](05-engineering.md)可以重算。

[回到首頁](../README.md) · [回到原話](00-record.md)
