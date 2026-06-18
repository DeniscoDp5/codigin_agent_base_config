# CLAUDE.md

Questo file fornisce indicazioni a Claude Code quando lavora in questo repository.

## Panoramica del progetto

Progetto base / template per nuovi agenti. Descrivi qui scopo e struttura man
mano che cresce.

## Server MCP configurati

La configurazione MCP per Claude Code si trova in `.mcp.json`:

- **github** — accesso a repository, issue e pull request di GitHub.
  Richiede la variabile d'ambiente `GITHUB_PERSONAL_ACCESS_TOKEN`.
- **filesystem** — accesso in lettura/scrittura ai file all'interno della
  cartella del progetto (`.`).

### Setup

1. Crea un token GitHub (Settings → Developer settings → Personal access tokens).
2. Esporta la variabile prima di avviare Claude Code:
   ```bash
   export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_..."
   ```

## Struttura del progetto

- `.claude/commands/` — slash command personalizzati (Markdown con frontmatter).
- `.claude/agents/`   — definizioni di subagent.
- `.claude/hooks/`    — script per gli hook.
- `.claude/settings.json` — impostazioni condivise del progetto (committate).
- `.claude/settings.local.json` — impostazioni locali, NON committate.
- `.gemini/`          — configurazione equivalente per Gemini CLI.
- `.mcp.json`         — server MCP per Claude Code.
- `src/`              — codice sorgente.
- `docs/`             — documentazione.

## Convenzioni

- Lingua di lavoro: italiano.
- Mantieni il codice coerente con lo stile dei file circostanti.
- Le modifiche alle impostazioni MCP vanno replicate sia in `.mcp.json` (Claude)
  sia in `.gemini/settings.json` (Gemini) per mantenere allineate le due CLI.
