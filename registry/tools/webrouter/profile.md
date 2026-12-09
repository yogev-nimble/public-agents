## WebRouter

WebRouter gives an agent one interface to the web: `search`, `extract`, `answer`, `research`, `open_browser` and `browse`. The same call works whichever backend serves it, so a project can switch providers, add fallbacks or cap spend without changing its code. It ships as a Python library (`pip install webrouter`, import `web_router`) and as an MCP server for Claude Code, Cursor, VS Code and other MCP clients.

## Can an agent use it without an account?

Yes, for search and extract. Both work with no API key and no sign-up. Measured on 2026-12-09 with webrouter 0.18.0 from PyPI, no keys, an empty HOME and no `.env`: `search` returned three web results and `extract` returned the WebRouter documentation page.

Research, hosted browser agents and cloud browsers need at least one provider key. A key the user adds is billed by that provider, not by WebRouter. The `web-router://capabilities` resource of the MCP server lists which backends are configured and which variable would add each missing one.

## What it reads

`extract` returns web pages as text. From 0.18.0 it also reads PDF, Word, PowerPoint and Excel links locally with no key, with the `webrouter[extract]` extra installed (Office files also need LibreOffice).

- [Documentation](https://docs.webrouter.net/)
- [Source on GitHub](https://github.com/Nimbleway/webrouter)
- [Agent skill](https://github.com/Nimbleway/webrouter/blob/main/skills/web-router/SKILL.md)
- [Documentation index for agents](https://docs.webrouter.net/llms.txt)
