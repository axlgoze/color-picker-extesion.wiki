# 🩵 Architecture

![MVC](https://img.shields.io/badge/Pattern-MVC-C3B1E1?style=for-the-badge)
![ESM](https://img.shields.io/badge/JavaScript-ES_Modules-FFF1B6?style=for-the-badge&logo=javascript&logoColor=5A4E7C)

## 🧩 Module responsibilities

| 🪐 Module | 📖 Responsibility |
|---|---|
| 💜 `colorModel.js` | Color math, format conversion, `chrome.storage` read/write |
| 🌿 `popupView.js` | DOM rendering, copy-to-clipboard, event binding |
| 🍑 `controller.js` | Orchestration: calls the Model and returns the result to the View |
| 🩵 `main.js` | Entry point: loads the saved color on open and wires events |

## 🔄 Data flow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFD1DC','primaryTextColor':'#4A3F6B','primaryBorderColor':'#C3B1E1','lineColor':'#9A8FBF','secondaryColor':'#B5EAD7','tertiaryColor':'#FFF1B6','fontFamily':'Verdana'}}}%%
graph LR
    User((👤 User)):::user -->|Clicks Pick| Controller:::ctrl
    Controller -->|EyeDropper API| Screen[🖥️ Screen pixel]:::ext
    Screen -->|sRGBHex| Controller
    Controller -->|hex| Model[colorModel.js]:::model
    Model -->|palette array| Controller
    Controller -->|palette| View[popupView.js]:::view
    View -->|renders| DOM[🧱 DOM]:::ext
    Model -->|hex| Storage[(💾 chrome.storage.local)]:::store
    Storage -->|on popup open| Model

    classDef user fill:#FFD1DC,stroke:#C3B1E1,color:#4A3F6B
    classDef ctrl fill:#FFDAC1,stroke:#C3B1E1,color:#4A3F6B
    classDef model fill:#C3B1E1,stroke:#9A8FBF,color:#4A3F6B
    classDef view fill:#B5EAD7,stroke:#9A8FBF,color:#4A3F6B
    classDef store fill:#FFF1B6,stroke:#9A8FBF,color:#4A3F6B
    classDef ext fill:#C7CEEA,stroke:#9A8FBF,color:#4A3F6B
```

## 🎬 Selection sequence (simplified)

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#C7CEEA','primaryTextColor':'#4A3F6B','primaryBorderColor':'#C3B1E1','lineColor':'#9A8FBF','actorBkg':'#FFD1DC','actorBorder':'#C3B1E1','noteBkgColor':'#FFF1B6','signalColor':'#4A3F6B'}}}%%
sequenceDiagram
    actor U as 👤 User
    participant V as popupView
    participant C as controller
    participant M as colorModel
    participant S as chrome.storage

    U->>V: Click "Pick"
    V->>C: request pick
    C->>U: Open EyeDropper
    U-->>C: Select pixel (sRGBHex)
    C->>M: generate full palette(hex)
    M-->>C: palette[]
    C->>M: save color(hex)
    M->>S: set({ color })
    C-->>V: palette[]
    V-->>U: Render palette
    Note over U,V: ESC cancels with no changes
```

## 🗂️ Class / function map

![Class diagram](https://raw.githubusercontent.com/axlgoze/color-picker-extesion/main/assets/diagramaDeClases.png)

## 📁 Project structure

```
color-picker-extension/
├── public/
│   └── manifest.json         # Chrome Extension manifest (copied to dist/)
├── src/
│   └── js/
│       ├── colorModel.js     # Model: color math + storage
│       ├── popupView.js      # View: rendering + copy-to-clipboard
│       └── controller.js     # Controller: orchestration
├── tests/
│   ├── colorModel/           # Model unit tests (TDD)
│   ├── popupView/            # View unit tests (jsdom)
│   └── controller/           # Controller integration tests
├── assets/                   # Architecture diagrams
├── main.js                   # Popup entry point
├── main.css                  # Extension popup styles
├── index.html                # Popup HTML
├── vite.config.js            # Vite build + Vitest config
├── eslint.config.js          # ESLint flat config
└── .prettierrc               # Prettier config
```

## 🧰 Tech stack

| 🪐 Layer | 🛠️ Technology |
|---|---|
| Core | HTML5, CSS3, JavaScript ES Modules |
| Build | Vite 6 |
| Testing | Vitest + jsdom |
| Linting | ESLint 10 (flat config) + Prettier |
| Git hooks | Husky + lint-staged (pre-commit) |
| Extension API | EyeDropper API, `chrome.storage.local` |
| Manifest | Chrome Extension Manifest V3 |

⬅️ [Usage Guide](Usage-Guide) · ➡️ [Color Math](Color-Math)