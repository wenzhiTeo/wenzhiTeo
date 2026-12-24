<div align="center">

### Backend Developer · Go · BigQuery · AI Agent Tooling

By day I build Go services and BigQuery pipelines for a multi-platform analytics product.<br>
Outside work I build small, local-first tools that remove friction from everyday development.

</div>

## 💼 At Work

- **Go backend services** (Gin) behind analytics dashboards: query engines, caching and concurrency tuning.
- **BigQuery cost and latency:** partitioning, clustering and query rewrites, checking that results stay identical after each rewrite.
- **AI tooling for the team:** agent skills for live data lookup, code review, and turning PRDs into test cases and Postman/Newman runs.

## 🚀 Projects

Most of these run on your own machine, need few or no dependencies, and plug into the editors and agents you already use.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/wenzhiTeo/Landlord"><img src="assets/landlord.webp" alt="Landlord showing the project, command and parent process behind port 3000" width="100%"></a>
      <br><b><a href="https://github.com/wenzhiTeo/Landlord">Landlord</a></b> · <a href="https://github.com/wenzhiTeo/Landlord/releases/latest">Download for macOS</a>
      <br>Menu bar app that shows which project owns each port, and starts, restarts or stops your dev servers. Makes no network connections.
      <br><sub>Swift · SwiftUI</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://wenzhiteo.github.io/jelly-slime-3d-kit/"><img src="assets/jelly-slime.webp" alt="The nine translucent jelly slime characters" width="100%"></a>
      <br><b><a href="https://github.com/wenzhiTeo/jelly-slime-3d-kit">jelly-slime-3d-kit</a></b> · <a href="https://wenzhiteo.github.io/jelly-slime-3d-kit/">3D showroom</a>
      <br>My 3D side project: 9 low-poly game characters built from one shared body and 7 accessories. Free to use under CC0.
      <br><sub>Blender · Three.js · GLB/FBX</sub>
    </td>
  </tr>
</table>

### AI agent tooling

- [**skills**](https://github.com/wenzhiTeo/skills): 11 agent skills for backend work, from checking the data before coding to Postman/Newman test reports, cost-guarded BigQuery SQL and trace diagnosis. Installs as a Claude Code plugin.
- [**skill-switchboard**](https://github.com/wenzhiTeo/skill-switchboard): keep one copy of each skill and switch it on per agent, repo and git worktree. Python, web UI + CLI, runs with one `uvx` command.
- [**claude-open-in-ide**](https://github.com/wenzhiTeo/claude-open-in-ide): Claude Code mod that opens a project or `file:line` in VS Code, Cursor, Windsurf, Zed, JetBrains, CodeBuddy or Trae. TypeScript.
- [**model-gateway**](https://github.com/wenzhiTeo/model-gateway): connects your own OpenAI-compatible models to CodeBuddy and, experimentally, Antigravity, and retries `429` rate limits for you. Node.js, zero dependencies.

### Apps and developer tools

- [**omni-ai-bot**](https://github.com/wenzhiTeo/omni-ai-bot): AI assistant for Discord and WhatsApp with per-channel personas, image and PDF understanding, bill splitting, reminders and a web admin panel. Node.js, SQLite.
- [**dev-pocket-tools**](https://github.com/wenzhiTeo/dev-pocket-tools) ([live demo](https://wenzhi-tools.expo.app)): cURL cleaner, JSON explorer and Japanese kana trainer for web, iOS and Android. Expo, React Native.
- [**react-json-view-custom**](https://github.com/wenzhiTeo/react-json-view) ([npm](https://www.npmjs.com/package/react-json-view-custom)): fork of `@microlink/react-json-view` with a callback to control expand and collapse. Powers the JSON tree in dev-pocket-tools.
- [**gongfeng-ide-antigravity-bridge**](https://github.com/wenzhiTeo/gongfeng-ide-antigravity-bridge): opens Gongfeng IDE cloud workspaces in the editor you choose. Python, Remote-SSH.

### Notes

- [**engineering-notes**](https://github.com/wenzhiTeo/engineering-notes): short troubleshooting playbooks for Python, Django, PostgreSQL, Docker, Elasticsearch, Git and WSL2.

## 🧰 Tech Stack

**Backend & Data**<br>
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-008ECF?style=flat-square&logo=go&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

**Frontend & Apps**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white)

**Tooling & 3D**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Postman](https://img.shields.io/badge/Postman%20%2F%20Newman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
