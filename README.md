<div align="center">

### Backend Developer · Go · BigQuery · Developer Tools & AI Agent Tooling

By day I build Go backend services and BigQuery pipelines for a multi-platform analytics product (that code is private).<br>
Outside work I build small, local-first tools that remove friction from everyday development.

</div>

---

## 💼 At Work

- **Go backend services** (Gin) behind analytics dashboards: query engines, caching, concurrency tuning.
- **BigQuery cost & latency:** partitioning, clustering and query rewrites, verifying that results stay identical after each rewrite.
- **AI tooling for the team:** agent skills for live data lookup, code review, and PRD → test cases → Postman/Newman.

---

## 🧭 What I Care About

- **Local-first:** tools that run on your machine and keep your data there.
- **Zero or minimal dependencies:** less to install, less to break, easier to audit.
- **Fit into existing workflows:** bridges and extensions for the editors, terminals and platforms people already use.

---

## 🚀 Featured Projects

### Developer Tooling

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**Landlord**](https://github.com/wenzhiTeo/Landlord) · [Download](https://github.com/wenzhiTeo/Landlord/releases/latest) | macOS menu bar app that shows which project owns each port, and launches, restarts and stops local dev servers. Docker/OrbStack ports are grouped separately. 100% local, no third-party dependencies. | Swift · SwiftUI |
| [**skill-switchboard**](https://github.com/wenzhiTeo/skill-switchboard) | Keep one copy of each AI agent skill and switch it on per agent (Claude Code, CodeBuddy, Antigravity), per repo and per git worktree, via symlinks. Local web UI + CLI; runs with one `uvx` command. | Python (stdlib) |
| [**claude-open-in-ide**](https://github.com/wenzhiTeo/claude-open-in-ide) | Claude Code mod with right-click actions and an `/open-in-ide` command that jumps to a project or `file:line` in VS Code, Cursor, Windsurf, Zed, JetBrains, CodeBuddy or Trae. | TypeScript |
| [**gongfeng-ide-antigravity-bridge**](https://github.com/wenzhiTeo/gongfeng-ide-antigravity-bridge) | Lets you choose which editor (VS Code, Antigravity, Cursor, Windsurf) opens a Gongfeng IDE cloud workspace. | Python · Remote-SSH |

### AI & APIs

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**skills**](https://github.com/wenzhiTeo/skills) | 11 agent skills for backend work: data checks before coding, test cases → Postman/Newman reports, API docs, read-only SQL with a BigQuery cost guard, and trace and alert diagnosis. Installs as a Claude Code plugin. | Python · Node.js · Bash |
| [**model-gateway**](https://github.com/wenzhiTeo/model-gateway) | Zero-dependency local gateway that plugs your own OpenAI-compatible models into clients such as CodeBuddy and, experimentally, Antigravity. Absorbs upstream HTTP 429 rate limits by honoring `Retry-After` or backing off, then streams the final response. | Node.js |
| [**omni-ai-bot**](https://github.com/wenzhiTeo/omni-ai-bot) | AI assistant for Discord and WhatsApp with pluggable LLM backends (Gemini today), per-channel personas, image/PDF understanding, utility bill splitting, one-off and recurring reminders, and a built-in web admin panel. | Node.js · SQLite |

### Apps & Libraries

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**dev-pocket-tools**](https://github.com/wenzhiTeo/dev-pocket-tools) · [Live demo](https://wenzhi-tools.expo.app) | Developer utilities and a Japanese kana trainer for Web, iOS and Android: cURL builder, JSON formatter and tree viewer, gojūon flashcards. | Expo · React Native · TypeScript |
| [**react-json-view-custom**](https://github.com/wenzhiTeo/react-json-view) · [npm](https://www.npmjs.com/package/react-json-view-custom) | Fork of `@microlink/react-json-view` that adds an `onToggleCollapsed` callback to intercept expand/collapse clicks. Powers the JSON tree in dev-pocket-tools. | React |

---

## 📚 Knowledge Base

[**engineering-notes**](https://github.com/wenzhiTeo/engineering-notes): 19 engineering notes and troubleshooting playbooks for Python, Django, PostgreSQL, Docker, Elasticsearch, Git, WSL2 and modern web tooling.

---

## 🎲 Side Interest: 3D & Game Assets

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**jelly-slime-3d-kit**](https://github.com/wenzhiTeo/jelly-slime-3d-kit) · [3D showroom](https://wenzhiteo.github.io/jelly-slime-3d-kit/) | CC0 low-poly translucent jelly slime pack: 9 character classes built from one shared body plus 7 modular accessories, with eye-expression blend shapes. Ships as GLB, FBX and Blender sources for Unity, Godot, Unreal and Three.js, with an interactive 360° web showroom. | Blender · Three.js · GLB/FBX |

---

## 🧰 Tech Stack

**Languages**<br>
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)

**Backend & Data**<br>
![Gin](https://img.shields.io/badge/Gin-008ECF?style=flat-square&logo=go&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)

**Frontend & Mobile**<br>
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white)

**Tooling & Infra**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Postman](https://img.shields.io/badge/Postman%20%2F%20Newman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Remote-SSH](https://img.shields.io/badge/Remote--SSH-007ACC?style=flat-square)
![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)

**3D**<br>
![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![glTF](https://img.shields.io/badge/glTF%20%2F%20GLB-87C540?style=flat-square)
![FBX](https://img.shields.io/badge/FBX-555555?style=flat-square)
