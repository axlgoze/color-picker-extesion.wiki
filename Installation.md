# 💜 Installation

![Time](https://img.shields.io/badge/Estimated_time-2_minutes-B5EAD7?style=flat-square)
![Browsers](https://img.shields.io/badge/Chrome_·_Edge_·_Brave-Compatible-C7CEEA?style=flat-square)

## 📋 Requirements

- 🌿 **Node.js** and **npm** installed
- 🪐 A **Chromium-based browser** with EyeDropper API and Manifest V3 support (Chrome, Edge or Brave)
- 💜 **Git**

## 🚀 Step by step

### 1️⃣ Clone and build

```bash
git clone https://github.com/axlgoze/color-picker-extesion.git
cd color-picker-extesion
npm install
npm run build
```

> [!NOTE]
> The build generates the `dist/` folder, which is the one you load into the browser.

### 2️⃣ Load the extension

| Browser | Extensions URL |
|---|---|
| 🪐 Chrome | `chrome://extensions` |
| 🩵 Edge | `edge://extensions` |
| 🍑 Brave | `brave://extensions` |

1. Enable **Developer mode** (toggle in the top-right corner)
2. Click **Load unpacked**
3. Select the **`dist/`** folder
4. Click the extension icon in the toolbar 🎉

## 🩹 Common issues

> [!WARNING]
> **Manifest not found / load error:** make sure you select `dist/` and not the project root. Vite only copies what lives in `public/` into `dist/`, which is why `manifest.json` must be there.

> [!TIP]
> After changing the code, run `npm run build` again and click the **reload** button of the extension on the extensions page.

⬅️ [Home](Home) · ➡️ [Usage Guide](Usage-Guide)