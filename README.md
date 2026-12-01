# Web Application User Manual

คู่มือใช้งาน Web Application

สร้างคู่มือการใช้งานระบบ Web Application ครอบคลุมทั้ง Interactive HTML (พร้อม Sidebar, Search, Print-to-PDF) และ Markdown รองรับ Antigravity, Claude Code, Codex

- Version 1.0.2 · Catalog status Ready
- Packaging patch: Codex paths now match the catalog; skill files are unchanged from v1.0.1.
- [Installable ZIP](https://github.com/codelv8-org/skill-webapp-user-manual/releases/download/v1.0.2/webapp-user-manual-1.0.2.zip) · [SHA-256](https://github.com/codelv8-org/skill-webapp-user-manual/releases/download/v1.0.2/webapp-user-manual-1.0.2.zip.sha256)
- [Skill instructions](skills/webapp-user-manual/SKILL.md) · [Original catalog source](https://github.com/codelv8-org/skills/tree/aeacb00152863d9fd89a0d80d8a8be84fccc55b2/skills/webapp-user-manual)


## Install

Extract the ZIP and copy the entire webapp-user-manual folder to the relevant skills directory. The resulting directory contains webapp-user-manual/SKILL.md. Review an existing installation before replacing it.

| Agent | Workspace | User |
| --- | --- | --- |
| antigravity | .agent/skills | ~/.gemini/config/skills |
| claude-code | .claude/skills | ~/.claude/skills |
| codex | .codex/skills | ~/.codex/skills |

Start a new session in the target workspace. Check the skill instructions for optional runtimes, assets, and version requirements.

## Source and licenses

The package is based on the tracked skill directory from the source revision linked above. Version 1.0.1 makes documentation links relative so the templates, scripts and examples can be opened after extraction. The [original catalog](https://github.com/codelv8-org/skills/blob/aeacb00152863d9fd89a0d80d8a8be84fccc55b2/README.md) identifies the library as MIT. Existing attribution and file-specific third-party terms still apply. Catalog-hosted examples retain their original URLs.
