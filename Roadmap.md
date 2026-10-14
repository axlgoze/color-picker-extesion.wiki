# 🌿 Roadmap

![Status](https://img.shields.io/badge/Status-Evolving-FFF1B6?style=for-the-badge)

## 🗓️ Upcoming improvements

- [ ] 🔔 **Toast notification on copy** (replaces title-based feedback)
- [ ] 🕘 **History** of the last N picked colors
- [ ] 📤 **Export palette** as CSS variables or JSON
- [ ] 👁️ **Color blindness simulation mode**

## 🧭 Big picture

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFD1DC','primaryTextColor':'#4A3F6B','primaryBorderColor':'#C3B1E1','lineColor':'#9A8FBF'}}}%%
graph LR
    A[✅ v1<br/>Pick + Palette + Copy + Storage]:::done --> B[🔔 Toast]:::next
    B --> C[🕘 History]:::next
    C --> D[📤 Export CSS/JSON]:::later
    D --> E[👁️ Color blindness]:::later

    classDef done fill:#B5EAD7,stroke:#9A8FBF,color:#4A3F6B
    classDef next fill:#FFF1B6,stroke:#9A8FBF,color:#4A3F6B
    classDef later fill:#C7CEEA,stroke:#9A8FBF,color:#4A3F6B
```

## 🤝 Want to contribute?

1. 🍴 Fork the repository
2. 🌱 Create a branch: `git checkout -b feature/my-improvement`
3. ✅ Write tests first (TDD) and make sure `npm test` passes
4. 🚀 Open a Pull Request

⬅️ [Lessons Learned](Lessons-Learned) · ➡️ [FAQ](FAQ)