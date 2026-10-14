# 💜 Lessons Learned

Real bugs from development and what they taught us.

| 🐛 Issue | 💡 Lesson |
|---|---|
| `const arr = [3]` instead of `arr = []` | `[3]` creates an array **containing the number 3**, not an array of length 3 |
| `calculateSimilarColors` map overwrote all 3 slots with the same `newHue` | Each map iteration must use its own loop variable, not a shared accumulator |
| `rgbToHsl(rgbObj)` instead of `rgbToHsl(r, g, b)` | Always check function signatures; JS silently passes `NaN` through math |
| `hexToRgb` results used without normalizing to 0–1 | The function returns 0–255 channels; `rgbToHsl` expects 0–1. Must divide by 255 |
| `box.style.backgroundColor` returns `rgb()`, not hex | Browsers normalize all inline colors to `rgb()`. Use a `data-hex` attribute instead |
| `pointer-events: none` on RGB labels | Blocks **all** mouse events, including click and cursor change; use `cursor: pointer` |
| `manifest.json` missing from `dist/` | Vite only copies the `public/` folder. The manifest must live there |
| `vi.mock()` in the same file as behavior tests | Mocking a module replaces it with a dummy; you can't test real logic in the same file |

## 🌱 Takeaways

> [!IMPORTANT]
> 1. **Tests first** caught most of these bugs before they ever reached the browser.
> 2. **Function signatures matter:** JavaScript won't warn you when you pass the wrong shape.
> 3. **Know your build tool:** many "mysterious" bugs were just Vite conventions.

⬅️ [Testing](Testing) · ➡️ [Roadmap](Roadmap)