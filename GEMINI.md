# GEMINI.md

Questo file fornisce indicazioni a Gemini CLI quando lavora in questo repository.

## Panoramica del progetto

Progetto base / template per nuovi agenti. Descrivi qui scopo e struttura man
mano che cresce.

## Server MCP configurati

La configurazione MCP per Gemini CLI si trova in `.gemini/settings.json`
(sezione `mcpServers`):

- **github** — accesso a repository, issue e pull request di GitHub.
  Richiede la variabile d'ambiente `GITHUB_PERSONAL_ACCESS_TOKEN`.
- **filesystem** — accesso in lettura/scrittura ai file all'interno della
  cartella del progetto (`.`).

### Setup

1. Crea un token GitHub (Settings → Developer settings → Personal access tokens).
2. Esporta la variabile prima di avviare la CLI:
   ```bash
   export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_..."
   ```

## Struttura del progetto

- `.gemini/commands/`  — slash command personalizzati (file TOML).
- `.gemini/settings.json` — impostazioni e server MCP per Gemini CLI.
- `.claude/`           — configurazione equivalente per Claude Code.
- `src/`               — codice sorgente.
- `docs/`              — documentazione.

## Convenzioni

- Lingua di lavoro: italiano.
- Mantieni il codice coerente con lo stile dei file circostanti.
- Le modifiche alle impostazioni MCP vanno replicate sia in `.gemini/settings.json`
  (Gemini) sia in `.mcp.json` (Claude) per mantenere allineate le due CLI.
