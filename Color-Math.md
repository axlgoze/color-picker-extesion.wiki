# 🍑 Color Math

Key design decisions behind the palettes.

## 🤔 Why HSL instead of RGB subtraction?

| Approach | How | Result |
|---|---|---|
| ❌ **RGB subtraction** | `255 - r, 255 - g, 255 - b` | "Inverts" brightness levels |
| ✅ **HSL rotation** | `H + 180°` | True color-theory complementary |

HSL rotation was chosen because it produces the **actual complementary hue**, the color directly across the color wheel, which is what designers expect.

## 🌈 Analogous angles: `[-30°, -15°, +30°]`

The symmetric set `[-30°, 0°, +30°]` was deliberately avoided because the 0° offset just **duplicates the base color**. The asymmetric set gives three visually distinct colors while staying within the analogous zone.

## 🧪 Worked example with `#FF5733`

Base: `hsl(11°, 100%, 60%)`

| 🏷️ Label | 🔄 Transformation | 🎨 Approximate result |
|---|---|---|
| 🪐 `selected` | — | ![](https://img.shields.io/badge/-%20%20%20%20%20%20-FF5733) `#FF5733` |
| 💜 `complementary` | H + 180° → 191° | ![](https://img.shields.io/badge/-%20%20%20%20%20%20-33DAFF) `#33DAFF` |
| 🌿 `analogous` | H − 30° → 341° | ![](https://img.shields.io/badge/-%20%20%20%20%20%20-FF3374) `#FF3374` |
| 🍑 `analogous` | H − 15° → 356° | ![](https://img.shields.io/badge/-%20%20%20%20%20%20-FF3341) `#FF3341` |
| 🍋 `analogous` | H + 30° → 41° | ![](https://img.shields.io/badge/-%20%20%20%20%20%20-FFBE33) `#FFBE33` |

> [!NOTE]
> The example values are hand-rounded for illustration; real output may differ slightly due to rounding in the conversion.

## 🧬 Calculation pipeline

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFD1DC','primaryTextColor':'#4A3F6B','primaryBorderColor':'#C3B1E1','lineColor':'#9A8FBF'}}}%%
graph LR
    A[HEX]:::a --> B[hexToRgb<br/>0–255]:::b
    B --> C[÷ 255<br/>normalize 0–1]:::c
    C --> D[rgbToHsl]:::d
    D --> E[Rotate hue<br/>±angle]:::e
    E --> F[hslToRgb]:::d
    F --> G[RGB / HEX]:::a

    classDef a fill:#FFD1DC,stroke:#C3B1E1,color:#4A3F6B
    classDef b fill:#C7CEEA,stroke:#9A8FBF,color:#4A3F6B
    classDef c fill:#FFF1B6,stroke:#9A8FBF,color:#4A3F6B
    classDef d fill:#C3B1E1,stroke:#9A8FBF,color:#4A3F6B
    classDef e fill:#B5EAD7,stroke:#9A8FBF,color:#4A3F6B
```

## ⚛️ The "Atomic Palette Entity"

`generateFullPallete` returns an array where each item is a **self-contained** object:

```js
{ hex: '#FF5733', rgb: 'rgb(255, 87, 51)', label: 'selected' }
```

This was a conscious decision over returning `{ hex: [], rgb: [] }` arrays: the atomic format **keeps hex and rgb tightly coupled**, so the View never has to zip two arrays together.

⬅️ [Architecture](Architecture) · ➡️ [Development and Quality](Development-and-Quality)