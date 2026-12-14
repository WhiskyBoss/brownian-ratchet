# 布朗棘輪與漲落定理 Brownian Ratchet & Jarzynski Equality

閃爍棘輪（flashing ratchet）過阻尼 Langevin 模擬：不對稱鋸齒勢周期開關驅動定向漂移；並以諧振阱剛性切換（k:1→4）的大量軌跡功統計驗證 Jarzynski 等式 ⟨e^(−W/k_BT)⟩=e^(−ΔF/k_BT)。種子 RNG（mulberry32）確保可重現。

## 功能
- 勢壘高度 V₀、閃爍周期、 不對稱參數 a、負載力滑桿與預設（對稱勢／無勢／大負載失速）
- 鋸齒勢、粒子系綜直方圖、平均位移 ⟨x⟩(t)、功分布 P(W) 圖
- 漂移速度、⟨e^(−W)⟩ vs 理論 √(k₀/k₁)、⟨W⟩ vs ΔF 即時顯示
- 零外部相依、zh-Hant、行動裝置優先；`window.__app` 暴露 `simulateRatchet`/`jarzynski`/`createRng` 供測試

## 免責聲明
非營利教育用途之教學模型／示意模擬。Euler–Maruyama 離散與有限粒子/軌跡數帶來統計誤差；忽略慣性與真實分子馬達化學細節，不應作為實驗設計依據。
