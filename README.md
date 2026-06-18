# Base Project Agent Structure

Template base per nuovi progetti/agenti, pronto da committare. Include la
configurazione per **Claude Code** e **Gemini CLI**, con cartelle dei comandi,
subagent, hook e i file di configurazione MCP per entrambe le CLI.

## Struttura

```
.
├── .claude/                  # Configurazione Claude Code
│   ├── commands/             # Slash command (Markdown + frontmatter)
│   │   └── example.md
│   ├── agents/               # Definizioni di subagent
│   ├── hooks/                # Script per gli hook
│   └── settings.json         # Impostazioni condivise (committate)
├── .gemini/                  # Configurazione Gemini CLI
│   ├── commands/             # Slash command (TOML)
│   │   └── example.toml
│   └── settings.json         # Impostazioni + server MCP
├── .mcp.json                 # Server MCP per Claude Code
├── CLAUDE.md                 # Contesto/istruzioni per Claude Code
├── GEMINI.md                 # Contesto/istruzioni per Gemini CLI
├── src/                      # Codice sorgente
├── docs/                     # Documentazione
└── .gitignore
```

## Server MCP

Sono preconfigurati due server, allineati tra le due CLI:

| Server      | Scopo                                        | Requisiti                          |
|-------------|----------------------------------------------|------------------------------------|
| github      | Repo, issue e pull request di GitHub         | `GITHUB_PERSONAL_ACCESS_TOKEN`     |
| filesystem  | Lettura/scrittura file nel progetto (`.`)    | —                                  |

Claude Code legge `.mcp.json`; Gemini CLI legge la sezione `mcpServers` di
`.gemini/settings.json`. Mantieni allineati i due file quando aggiungi server.

## Come usare questo template

1. Copia/clona la cartella nel nuovo progetto.
2. Esporta il token GitHub: `export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_..."`.
3. Aggiungi i tuoi comandi in `.claude/commands/` (Markdown) e
   `.gemini/commands/` (TOML).
4. Aggiorna `CLAUDE.md` e `GEMINI.md` con la descrizione del progetto.
