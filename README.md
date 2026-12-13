# 超新星光變曲線與標準燭光（supernova-curves）

Ia 型超新星光變曲線、Phillips 關係與距離模數計算，並與 Ibc、II-P 型比較。

**Live URL:** https://kavalan-whisky.github.io/supernova-curves/

## Features
- Canvas 光變曲線（視星等 vs 相位，星等軸反轉），Ia／Ibc／II-P 可開關比較，相位標記
- Stretch 控制：相位縮放、Δm₁₅ 估計、Phillips 關係校正峰值絕對星等 M_B≈−19.30+0.90(Δm₁₅−1.10)
- 距離模數 μ=5log₁₀(d_Mpc)+25、消光、峰值／相位視星等、相對流量 10^(−0.4Δm)
- 反推距離計算機：觀測峰值星等 → μ → 距離；H₀ 控制與低紅移近似 z≈H₀d/c
- 繁體中文、手機優先響應式、單檔零外部依賴

## Caveats（近似與限制）
- 光變曲線為示意模板，非 SALT2 擬合模型，亦非觀測資料
- Phillips 係數與 Ibc／II-P 典型峰值星等為約略值（分布寬，依波段與樣本而異）
- 紅移為低 z 近似，忽略宇宙學光度距離、K 修正與宿主消光細節

## Local run
直接以瀏覽器開啟 `index.html` 即可（無需伺服器或網路）；或 `python3 -m http.server` 後開啟 localhost。
