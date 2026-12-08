# Keel starter

Template per avviare ogni nuovo prodotto (MVP) con il [framework Keel](https://github.com/simocontini/Keel).
Template to start every new product (MVP) with the 86k framework.

## Per gli agenti AI / For AI agents

Se ti hanno chiesto di usare questo template / If you were asked to use this template:

1. Lavora nella radice del progetto dell'utente. Se la radice è già una repository creata da questo template
   (contiene `AGENTS.md` e `package.json` con nome `86k-mvp-starter`), passa al punto 2. Se è vuota, esegui
   `npx --yes --package github:simocontini/Keel 86k new`: copia lo starter e installa le dipendenze. Se non è
   ancora una repository Git, esegui `git init -b main` e fai un primo commit con i file dello starter; prima di
   aprire la PR chiedi all'utente di collegare una repository GitHub come `origin` (finché manca `origin/main`,
   usa `--base main` nei controlli). Se contiene altri file, fermati e chiedi all'utente di creare un repository
   con **Use this template** (o di partire da una cartella vuota). Non clonare questa repository in una
   sottocartella e non usarla solo come riferimento. / Work in the user's project root. If it already is a
   repository created from this template (`AGENTS.md` plus a `package.json` named `86k-mvp-starter`), go to step 2.
   If it is empty, run `npx --yes --package github:simocontini/Keel 86k new` there; if it is not a Git repository
   yet, run `git init -b main`, commit the starter files as the first commit, and ask the user to connect a GitHub
   repository as `origin` before the PR (use `--base main` for the checks until `origin/main` exists). If it holds
   other files, stop and ask the user to create a repository from the template or start from an empty folder.
2. Esegui `pnpm install`, poi leggi `AGENTS.md` e segui `.agents/skills/bootstrap-mvp/SKILL.md` passo per passo.
   / Run `pnpm install`, then follow `AGENTS.md` and the `bootstrap-mvp` skill step by step.
3. Fai all'utente tutte le domande della skill, senza proporre nome, descrizione o prima funzione.
   Chiedi sempre se ha un design system da caricare, prima delle domande su colore, logo e lingua.
   Non copiare componenti dal repository del framework: li installa `86k bootstrap`.
   / Ask every question in the skill, including whether the user has a design system to load. Never copy components from the framework repository: `86k bootstrap` installs them.

## Come si usa

1. Su GitHub premi **Use this template** e dai alla nuova repository il nome del prodotto.
2. Apri la nuova repository nel tuo agente (Claude Code, Codex, Cursor o Replit Agent).
3. L'agente legge `AGENTS.md`, non trova `.framework/project.json` ed esegue la skill `bootstrap-mvp`:
   ti chiede cosa costruire, se hai un design system (altrimenti usa 86k Admin UI) e i dati del brand,
   poi lancia `86k bootstrap`, verifica i controlli e apre la prima PR.

Il framework è pubblico e si installa via HTTPS dal tag di rilascio: non servono chiavi SSH,
deploy key o secret. Vedi la [guida](https://github.com/simocontini/Keel/blob/main/docs/getting-started.it.md).

## How to use it

1. On GitHub choose **Use this template** and name the new repository after the product.
2. Open the new repository in your coding agent.
3. The agent reads `AGENTS.md`, finds no `.framework/project.json` and runs the `bootstrap-mvp` skill.

The framework is public and installs over HTTPS from its release tag, with no SSH key, deploy key or secret.

## Prompt pronti / Ready prompts

Da una cartella vuota (nuova app Replit, nuova cartella per Claude Code):

```text
Esegui `npx --yes --package github:simocontini/Keel 86k new` nella radice del progetto, poi fai quello che stampa.
Voglio una dashboard admin per <chi la usa>.
```

Da un repository creato con **Use this template** e aperto nell'agente (Replit: Import from GitHub):

```text
Leggi AGENTS.md e segui la skill bootstrap-mvp. Voglio una dashboard admin per <chi la usa>.
```

## Manutenzione del template

Questa repository si rigenera con `86k init` dal framework. Per aggiornarla: cambia il tag
del framework in `package.json` (`#vX.Y.Z`) e nella voce di `.framework/approved-dependencies.json`, esegui `pnpm install` e `pnpm exec 86k sync`, poi apri una PR.
Non sviluppare prodotti qui.
