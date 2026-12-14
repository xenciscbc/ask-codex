---
description: "With no selection, ask-codex passes gpt-6.3-astra and high even when Codex is configured for another model and low effort."
max_turns: 30
timeout_seconds: 900
allowed_tools: [Skill, Bash, Read, Glob, Grep, Write]
---

/ask-codex:ask Why does fetchUser in src/user.js return an empty object when the API times out?
