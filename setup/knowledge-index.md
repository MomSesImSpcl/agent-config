# knowledge-index

MCP server with one tool, `search_knowledge`: searches docs by section (Markdown, reStructuredText, AsciiDoc, HTML, text, PDF) (the current project, plus folders that installed plugins mark with a `knowledge-index.json`) and returns only the matching sections within a token budget. `SHARED.md` says when to use it.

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

## Language servers (optional, Claude Code)

The same marketplace has `csharp-lsp`, `markdown-lsp`, `json-lsp` and `yaml-lsp` (formerly in the deleted `code-intel` repo). They give agents the `LSP` tool and diagnostics after edits, and tell the agent at session start when LSP beats grep. Each server must be on `PATH`: install with `pwsh ~/knowledge-index/setup-lsp.ps1 -RepoPath <project>` (needs a clone), then `claude plugin install <plugin>@knowledge-index`. Steps: the knowledge-index README, "Language servers".

The sync script warns at session start while it is missing, and pulls updates into `~/knowledge-index` at each session start.
