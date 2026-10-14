# 🪐 Testing

![Tests](https://img.shields.io/badge/Tests-25_across_7_suites-B5EAD7?style=for-the-badge&logo=vitest&logoColor=5A4E7C)
![TDD](https://img.shields.io/badge/Methodology-TDD-FFD1DC?style=for-the-badge)

The model layer was built with strict **TDD (Red → Green → Refactor)**.

```bash
npm test
# 25 tests across 7 suites — all green ✅
```

## 🧪 Suites

| 🪐 Test file | 🔍 What it covers |
|---|---|
| `colorModel.test.js` | `hexToRgb` edge cases: null, empty, 3-char shorthand, invalid length |
| `calculateComplementaryColor.test.js` | Hue rotation correctness, null/empty guard |
| `calculateSimilarColors.test.js` | Analogous hue offsets |
| `generateFullPalette.test.js` | Full palette shape and values |
| `saveColorToStorage.test.js` | `chrome.storage` mock: save + load |
| `popupView.test.js` | DOM rendering, child element counts, background-color |
| `controller.test.js` | EyeDropper: success, cancellation (ESC), unsupported browser |

## 🏗️ Test pyramid

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#C7CEEA','primaryTextColor':'#4A3F6B','primaryBorderColor':'#9A8FBF','lineColor':'#9A8FBF'}}}%%
graph TB
    I[🎮 Controller<br/>integration]:::i --> V[🖼️ popupView<br/>jsdom]:::v
    V --> M[🧮 colorModel<br/>unit · TDD]:::m

    classDef i fill:#FFDAC1,stroke:#9A8FBF,color:#4A3F6B
    classDef v fill:#B5EAD7,stroke:#9A8FBF,color:#4A3F6B
    classDef m fill:#FFD1DC,stroke:#9A8FBF,color:#4A3F6B
```

## 💡 Good practices applied

- 🌿 Use a `data-hex` attribute in the DOM instead of reading `style.backgroundColor` (browsers normalize it to `rgb()`)
- 🌿 Don't mix `vi.mock()` with real-behavior tests in the same file
- 🌿 Always test error paths: `null` values, ESC cancellation and unsupported browsers

⬅️ [Development and Quality](Development-and-Quality) · ➡️ [Lessons Learned](Lessons-Learned)