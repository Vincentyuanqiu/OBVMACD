# OBVMACD
# 📈 OBV-MACD QQQ Exit Timing Strategy

## Overview

This project implements a **volume–price hybrid indicator (OBV-MACD)** combined with a **volatility regime filter (VIX term structure)** to identify:

> **Optimal exit timing before major drawdowns in QQQ**

Unlike traditional alpha strategies, this framework is **intentionally long-biased**, reflecting the structural upward drift of QQQ (Invesco QQQ Trust).

The goal is NOT to predict bottoms, but to:
- Stay invested during normal conditions  
- Exit during **overheated + fragile regimes**

---

## 🔧 Indicator Construction

### 1. Heikin-Ashi Price Transformation

We use Heikin-Ashi close to smooth directional noise:

`HA_Close_t = (Open_t + High_t + Low_t + Close_t) / 4`

Direction signal:

```
sign_t = 
    +1  if HA_Close_t > HA_Close_{t-1}
    -1  if HA_Close_t < HA_Close_{t-1}
     0  otherwise
```

**Intuition:**
- Removes short-term noise  
- Captures more stable trend direction  

---

### 2. OBV-like Cumulative Volume

We construct a smoothed OBV-style process:

`v_t = v_{t-1} + sign_t * Volume_t`

**Interpretation:**
- Positive accumulation → buying pressure  
- Negative accumulation → selling pressure  

---

### 3. Volume-to-Price Mapping ("Shadow Price")

We map volume imbalance into price space:

`shadow_t = (v_t - MA(v_t)) / MA(|v_t - MA(v_t)|) * (High_t - Low_t)`

Construct synthetic price:

```
P*_t =
    High_t + shadow_t   if shadow_t > 0
    Low_t  + shadow_t   if shadow_t < 0
```

**Intuition:**
- Expands price when volume confirms trend  
- Compresses when volume is weak  
- Embeds volume into price dynamics  

---

### 4. OBV-MACD Signal

Apply smoothing:

`OBVEMA_t = EMA(P*_t)`

`OBVMACD_t = MA(OBVEMA_t)`

(Using DEMA-style smoothing for responsiveness)

---

## 🌪 Volatility Filter: VIX Term Structure

Define:

`VIX_Ratio_t = VIX_t / VIX3M_t`

Then smooth:

`VIXRatio_MA_t = MA(VIX_Ratio_t)`

**Interpretation:**
- VIX Ratio < 1 → calm market (contango)  
- VIX Ratio > 1 → stress regime (backwardation)  

---

## 📊 Trading Logic

### Buy Condition

```
OBVMACD_t <= 10
AND
VIX_Ratio_t < VIXRatio_MA_t
```

✔ Market is:
- Not overheated  
- Low volatility regime  

---

### Sell Condition (Alert-based)

Define alert:

`Alert_t = 1 if (OBVMACD_t > 20 OR OBVMACD_t is recent historical high)`

Sell rule:

```
Alert_t == 1
AND
VIX_Ratio_t > VIXRatio_MA_t
```

✔ Market is:
- Overheated (price-volume extreme)
- Entering risk-off regime  

---

## 🧠 Signal Interpretation

### When OBVMACD increases

Occurs when:
- Persistent positive volume flow  
- Price increases confirmed by volume  
- Trend participation is strong  

➡ Interpretation:
> Market is becoming **overextended / crowded**

---

### When OBVMACD decreases

Occurs when:
- Volume weakens  
- Trend loses participation  

➡ Interpretation:
> Momentum is fading → healthier regime  

---

## ⚠️ Scenario Analysis

### 1. Strong Bull Trend (Healthy)
- OBVMACD: moderate (5–15)  
- VIX Ratio: below MA  

➡ Stay long  

---

### 2. Overheated Rally
- OBVMACD: very high (>20 or new high)  
- Strong one-sided volume  

➡ Alert triggered  

---

### 3. Pre-Crash Transition
- OBVMACD: still high  
- VIX Ratio crosses above MA  

➡ **SELL SIGNAL**

💡 Key insight:
> Detecting fragility after euphoria  

---

### 4. Panic / High Volatility
- OBVMACD drops  
- VIX elevated  

➡ Stay out  

---

### 5. Recovery Phase
- OBVMACD resets (≤10)  
- VIX Ratio falls below MA  

➡ **BUY BACK**

---

## 🎯 Strategy Philosophy (Important)

This is **NOT a symmetric trading strategy**.

### Structural Assumption

QQQ has:
- Long-term upward drift  
- Strong growth bias  

---

### Therefore

- ✅ Loose Buy Conditions  
- ❗ Strict Sell Conditions  

---

## Core Idea

> We are **default long QQQ**, and this model is designed to:

## 👉 Exit before major drawdowns

NOT to:
- Time bottoms  
- Trade frequently  

---

## 🧩 Interpretation Frameworks

### 1. Overheating Model
- OBVMACD ≈ market "temperature"  
- High values → bubble-like conditions  

---

### 2. Price–Volume Interaction Model
- Measures how volume pushes price beyond equilibrium  
- Extremes → unstable structure  

---

### 3. Regime Transition Model

Combines:
- Internal signal → OBVMACD  
- External risk → VIX structure  

➡ Detects shift from:
- Trend continuation → risk-off  

---

## 🚀 Key Advantages

- Combines **volume + price + volatility**
- Adaptive (uses relative extremes)
- Matches real trading behavior (long bias)
- Focuses on **risk control rather than prediction**

---

## ⚡ Future Improvements

- Rolling normalization of OBVMACD  
- Regime classification (ML-based)  
- Intraday extension  
- Cross-asset validation  

---

## 📌 Summary

This strategy answers one core question:

> **“When should I NOT be long QQQ?”**

By combining:
- Volume dynamics  
- Price structure  
- Volatility regime  

It provides a **robust exit timing framework** to:
- Avoid large drawdowns  
- Preserve long-term upside  