# Gavel Prep MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-gavelprep-gavelprep-mcp-338d94f6/badge.svg)](https://www.tensorblock.co/mcp/servers/github-gavelprep-gavelprep-mcp-338d94f6)

[![Gavel Prep MCP connector](https://glama.ai/mcp/connectors/com.gavelprep/gavel-prep/badges/score.svg)](https://glama.ai/mcp/connectors/com.gavelprep/gavel-prep)

Public, read-only remote **Model Context Protocol (MCP)** server for [Gavel Prep](https://gavelprep.com) mobile exam prep apps covering **CIA, CPA, CFA, CMA, EA, FRM, CFP, and CAIA** on iOS and Android.

- **Remote MCP Endpoint (Streamable HTTP, No Auth):** `https://gavelprep.com/mcp`
- **Official MCP Registry ID:** `com.gavelprep/gavel-prep`
- **Directory Listings:** [Glama Connector](https://glama.ai/mcp/connectors/com.gavelprep/gavel-prep) | [MCP.so Verified Listing](https://mcp.so/servers/gavel-prep)
- **Live Mobile App (iOS & Android):** [CIA Exam Prep 2027](https://gavelprep.com/cia-app) ([App Store](https://apps.apple.com/app/id6842394058) | [Google Play](https://play.google.com/store/apps/details?id=com.gavelprep.cia))
- **Discovery Docs:** [llms.txt](https://gavelprep.com/llms.txt) | [faqs.json](https://gavelprep.com/faqs.json) | [Support](https://gavelprep.com/support)

---

## Try It Online (Zero Install)

Browse the server's tools, inspect endpoint uptime, or test live JSON-RPC calls directly in your browser using the [Glama MCP Connector page](https://glama.ai/mcp/connectors/com.gavelprep/gavel-prep) and [Glama MCP Inspector](https://glama.ai/mcp/inspector).

---

## Connect From Any MCP Client

### Claude Code

```bash
claude mcp add --transport http gavel-prep https://gavelprep.com/mcp
```

### Cursor / VS Code / `mcp.json`

```json
{
  "mcpServers": {
    "gavel-prep": {
      "type": "http",
      "url": "https://gavelprep.com/mcp"
    }
  }
}
```

No API key, OAuth flow, or account signup is required.

---

## Available Tools (4)

| Tool | Description |
| --- | --- |
| `get_mobile_exam_app` | Returns live iOS/Android availability, official store links, syllabus unit counts, offline capabilities, mock exam lengths, and published mobile guides for CIA, CPA, CFA, CMA, EA, FRM, CFP, or CAIA. |
| `lookup_mobile_study_faq` | Searches 100 verified mobile study FAQs covering Airplane Mode offline access, GIAS syllabus updates, flashcards, timed mocks, and device workflows. |
| `get_mobile_practice_drill` | Fetches an editorial sample multiple-choice question with full right and wrong choice explanations plus a matching study flashcard. |
| `plan_commute_study_session` | Calculates realistic daily and weekly phone question volume aligned with official exam pacing (such as 1.2 min/question for CIA). |

## Exposed Resources (3)

- `gavelprep://apps`: All 8 Gavel Prep mobile exam apps and release status.
- `gavelprep://guides`: 25 live mobile-first exam study guides and app comparisons.
- `gavelprep://faqs/summary`: Index of 100 verified mobile exam prep FAQs.

---

## Free Printable 4-Page CIA GIAS Cheat-Sheet PDFs

- [CIA Part 1 GIAS Cheat Sheet (4-page PDF)](https://gavelprep.com/downloads/reference-sheets/cia-part-1-gias-cheat-sheet.pdf)
- [CIA Part 2 GIAS Cheat Sheet (4-page PDF)](https://gavelprep.com/downloads/reference-sheets/cia-part-2-gias-cheat-sheet.pdf)
- [CIA Part 3 GIAS Cheat Sheet (4-page PDF)](https://gavelprep.com/downloads/reference-sheets/cia-part-3-gias-cheat-sheet.pdf)

---

## License & Disclosure

MIT License. Gavel Prep is an independent mobile exam prep publisher and is not affiliated with or endorsed by The IIA, AICPA, NASBA, CFA Institute, IMA, CAIA Association, IRS, GARP, or CFP Board.
