# 🍋 Development and Quality

## ⚙️ Available scripts

| 🪐 Command | 📖 What it does |
|---|---|
| `npm test` | Runs all tests (Vitest) |
| `npm run lint` | ESLint check |
| `npm run format` | Prettier format |
| `npm run build` | Vite production build → `dist/` |

## 🖌️ Code style

- ✨ Single quotes, semicolons, 2-space indent (enforced by Prettier)
- 🔍 ESLint `js/recommended` + `eslint-config-prettier`
- 🪝 Pre-commit hook via **Husky + lint-staged** automatically formats and lints staged files

## 🔁 Recommended workflow

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#B5EAD7','primaryTextColor':'#4A3F6B','primaryBorderColor':'#9A8FBF','lineColor':'#9A8FBF'}}}%%
graph LR
    A[🔴 Red<br/>failing test]:::r --> B[🟢 Green<br/>minimal code]:::g
    B --> C[🔵 Refactor]:::b
    C --> D[💾 git commit]:::y
    D --> E[🪝 pre-commit<br/>lint + format]:::p
    E --> A

    classDef r fill:#FFD1DC,stroke:#C3B1E1,color:#4A3F6B
    classDef g fill:#B5EAD7,stroke:#9A8FBF,color:#4A3F6B
    classDef b fill:#C7CEEA,stroke:#9A8FBF,color:#4A3F6B
    classDef y fill:#FFF1B6,stroke:#9A8FBF,color:#4A3F6B
    classDef p fill:#C3B1E1,stroke:#9A8FBF,color:#4A3F6B
```

> [!TIP]
> If the pre-commit hook fails, fix the reported lint errors and commit again; avoid `--no-verify`.

⬅️ [Color Math](Color-Math) · ➡️ [Testing](Testing)