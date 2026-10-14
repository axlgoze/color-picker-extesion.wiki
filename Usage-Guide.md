# 🌿 Usage Guide

![Demo](https://raw.githubusercontent.com/axlgoze/color-picker-extesion/main/assets/extinAction.png)

## 🎯 Picking a color

1. Open the extension popup
2. Click the **Pick** button
3. Move the cursor over **anywhere on the screen** and click the pixel you want
4. Done! You'll see the selected color and its full palette

> [!NOTE]
> Pressing `ESC` during selection cancels it without changing anything.

## 🎨 Understanding the palette

The palette is made of 5 colors:

| 🏷️ Label | 🎨 How it's obtained |
|---|---|
| 🪐 `selected` | The color you picked |
| 💜 `complementary` | Hue + 180° |
| 🌿 `analogous` | Hue − 30° |
| 🍑 `analogous` | Hue − 15° |
| 🍋 `analogous` | Hue + 30° |

## 📋 Copying values

| Action | Result |
|---|---|
| 🖱️ Click the **color box** | Copies the **HEX** value |
| 🖱️ Click the **RGB label** | Copies the **RGB** value |

## 💾 Persistence

The last picked color is saved with `chrome.storage.local` and **reloads automatically** every time you reopen the popup.

⬅️ [Installation](Installation) · ➡️ [Architecture](Architecture)