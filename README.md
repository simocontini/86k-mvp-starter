# 86k MVP starter

Template per avviare ogni nuovo prodotto (MVP) con il [framework 86k](https://github.com/simocontini/86k-ai-framework).
Template to start every new product (MVP) with the 86k framework.

## Come si usa

1. Su GitHub premi **Use this template** e dai alla nuova repository il nome del prodotto.
2. Apri la nuova repository nel tuo agente (Claude Code, Codex, Cursor o Replit Agent).
3. L'agente legge `AGENTS.md`, non trova `.framework/project.json` ed esegue la skill `bootstrap-mvp`:
   ti chiede cosa costruire, se hai un design system (altrimenti usa 86k Admin UI) e i dati del brand,
   poi lancia `86k bootstrap`, verifica i controlli e apre la prima PR.

Il framework è pubblico e si installa via HTTPS dal tag di rilascio: non servono chiavi SSH,
deploy key o secret. Vedi la [guida](https://github.com/simocontini/86k-ai-framework/blob/main/docs/getting-started.it.md).

## How to use it

1. On GitHub choose **Use this template** and name the new repository after the product.
2. Open the new repository in your coding agent.
3. The agent reads `AGENTS.md`, finds no `.framework/project.json` and runs the `bootstrap-mvp` skill.

The framework is public and installs over HTTPS from its release tag, with no SSH key, deploy key or secret.

## Manutenzione del template

Questa repository si rigenera con `86k init` dal framework. Per aggiornarla: cambia il tag
del framework in `package.json` (`#vX.Y.Z`) e nella voce di `.framework/approved-dependencies.json`, esegui `pnpm install` e `pnpm exec 86k sync`, poi apri una PR.
Non sviluppare prodotti qui.
