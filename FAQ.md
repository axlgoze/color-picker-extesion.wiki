# 🩵 Frequently Asked Questions

<details>
<summary>🪐 <b>Does it work on Firefox or Safari?</b></summary>

No. The extension relies on the **EyeDropper API** and **Manifest V3**, available in Chromium-based browsers (Chrome, Edge, Brave).
</details>

<details>
<summary>💜 <b>Why does the Pick button do nothing in my browser?</b></summary>

Your browser probably doesn't support EyeDropper. The extension detects this and handles it as an "unsupported browser" case. Update your browser to its latest version.
</details>

<details>
<summary>🌿 <b>What happens if I press ESC during selection?</b></summary>

The selection is cancelled and neither the saved color nor the displayed palette changes.
</details>

<details>
<summary>🍑 <b>Where is the last color stored?</b></summary>

In `chrome.storage.local`, locally in your browser. Nothing is sent to external servers.
</details>

<details>
<summary>🍋 <b>Why don't my code changes show up?</b></summary>

Run `npm run build` and reload the extension from your browser's extensions page.
</details>

<details>
<summary>🩵 <b>Can I copy the color in other formats?</b></summary>

Currently only HEX and RGB. Export as CSS variables or JSON is on the [Roadmap](Roadmap).
</details>

⬅️ [Roadmap](Roadmap) · 🏠 [Home](Home)