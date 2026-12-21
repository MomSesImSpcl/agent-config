# knowledge-index

MCP server with one tool, `search_knowledge`: searches Markdown docs by section (the current project, plus folders that installed plugins mark with a `knowledge-index.json`) and returns only the matching sections within a token budget. `SHARED.md` says when to use it.

## Claude Code

1. Install it:
   ```bash
   claude plugin marketplace add MomSesImSpcl/knowledge-index
   claude plugin install knowledge-index@knowledge-index
   ```
2. Restart Claude Code.

## Codex

1. Clone it once: `git clone https://github.com/MomSesImSpcl/knowledge-index ~/knowledge-index`
2. Add to `~/.codex/config.toml`:
   ```toml
   [mcp_servers.knowledge-index]
   command = "node"
   args = ["<home>/knowledge-index/src/main.js"]
   ```
   Replace `<home>` with the full path of your home folder. Codex finds the project's docs only; plugin markers are found through Claude Code's plugin list.

The sync script warns at session start while it is missing, and pulls updates into `~/knowledge-index` at each session start.
