# Geophysical Analysis of Topography and Earthquake Distribution in the Himalaya Region

喜馬拉雅山脈地形與地震分布之地球物理分析

## 1. Research Overview｜研究概述

本研究以喜馬拉雅山脈為研究區域，探討印度板塊與歐亞板塊碰撞所形成的地形特徵，以及區域地震活動的空間分布。

透過地形資料與 USGS 地震目錄，分析地震震央位置、深度分布及地形變化，並利用地震剖面觀察碰撞帶的地球物理特徵。

## 2. Study Area｜研究區域

研究範圍：

- Longitude：75°E–95°E
- Latitude：26°N–37°N
- Region：Himalaya and Tibetan Plateau

本區域位於印度板塊與歐亞板塊的碰撞帶，具有明顯的地形抬升及構造活動特徵。

## 3. Data Sources｜資料來源

### Earthquake Data
- Source: USGS Earthquake Catalog
- Time Range: 2000-01-01 onward
- Minimum Magnitude: M ≥ 5.0
- Maximum Profile Depth: 700 km

### Topographic Data
- Source: GMT Earth Relief
- Used for regional topographic mapping and elevation profiles.

## 4. Methodology｜研究方法

本研究使用 Python 與 PyGMT 進行資料處理及地圖繪製。

主要分析流程：

1. 蒐集並篩選 USGS 地震資料。
2. 擷取研究區域內的地震事件。
3. 依照地震深度分類：
   - Shallow: 0–70 km
   - Intermediate: 70–300 km
   - Deep: 300–700 km
4. 製作區域地形與地震分布圖。
5. 建立兩條南北向地震剖面：
   - A–B: 85°E
   - C–D: 90°E
6. 比較地形高程與地震深度分布。
7. 根據地形及地震分布討論區域構造特徵。

剖面走廊半寬設定為 100 km。

## 5. Results｜研究結果

研究區域共篩選出 400 筆地震事件。

| Earthquake Depth | Number | Percentage |
|---|---:|---:|
| Shallow (0–70 km) | 393 | 98.25% |
| Intermediate (70–300 km) | 7 | 1.75% |
| Deep (300–700 km) | 0 | 0% |
| Total | 400 | 100% |

### Cross-section Results

- 85°E A–B Profile: 43 earthquakes
- 90°E C–D Profile: 34 earthquakes
- Profile length: approximately 1,223 km each.
- Vertical Exaggeration (VE): approximately 1.0×

研究結果顯示，地震主要集中於淺層深度，地形則由南側低地向北側喜馬拉雅山脈及青藏高原逐漸升高。

## 6. Figures｜研究圖件

### Regional Topography and Earthquake Distribution

![Regional Map](figures/region_map%20(2).png)

### 85°E A–B Earthquake Cross-section

![85E Cross-section](figures/section_85E%20(1).png)

### 90°E C–D Earthquake Cross-section

![90E Cross-section](figures/section_90E%20(1).png)

## 7. Geophysical Interpretation｜地球物理解釋

喜馬拉雅山脈是印度板塊與歐亞板塊持續碰撞的結果。

板塊碰撞造成地殼縮短、增厚、褶皺與逆衝推覆，進而形成喜馬拉雅山脈及青藏高原的高地形。

本研究觀察到的淺層地震分布，與碰撞帶上部地殼的脆性變形及構造活動相符。

然而，目前地震資料並未呈現明顯且連續的深部傾斜地震帶，因此無法僅憑本研究結果確定深部板塊幾何形態。

## 8. Limitations｜研究限制

1. 本研究僅分析 2000 年以後且規模 M≥5.0 的地震事件。
2. 剖面走廊半寬設定為 100 km，地震投影位置可能與剖面線存在水平距離。
3. 部分 USGS 地震深度可能採用預設值或具有較大的估計不確定性。
4. 深層地震數量較少，不代表深部不存在構造活動。
5. 若要進一步了解深部構造，仍需結合地震波速度、接收函數、重力及 GPS 資料。

## 9. Repository Structure｜檔案架構

```text
Geophysics_2026_Himalaya/
│
├── README.md
├── hw2_geophysics.ipynb
├── Himalaya_Geophysics_Report.docx
├── 與gpt的對話連結.docx
│
└── figures/
    ├── region_map (2).png
    ├── section_85E (1).png
    └── section_90E (1).png
```

## 10. Tools｜使用工具

- Python
- Google Colab
- PyGMT
- GMT
- USGS Earthquake Catalog
- Google Drive
- GitHub

## 11. AI Collaboration｜AI 協作

本研究使用 ChatGPT 協助研究規劃、Python 程式撰寫、PyGMT 繪圖、程式錯誤排除、資料分析及報告整理。

AI 協作紀錄收錄於 Repository 中的 `與gpt的對話連結.docx`。

---

**Course Project: Geophysics 2026**  
**Research Topic: Himalaya Region**
