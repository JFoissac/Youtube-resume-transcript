---
titre: CONTEXT — YtResumeExtension
projet: YtResumeExtension
statut: dormant
last_reviewed: 2026-11-19
context_for_commit: ba3c09d3d267a3b9bffcb9481c8a55cfa33e9874
genere_le: 2026-12-02T17:39:15+01:00
genere: scripts/devbrain/memory.py
---

# CONTEXT — YtResumeExtension

> À lire **avant** de modifier ce projet. Généré depuis la fiche, git,
> les décisions et les statuts ; ne pas éditer à la main.

## Reprise

Extension Chrome : transcription YouTube → résumé IA

- État : **dormant** · fiche revue le 2026-11-19
- Validation : non renseigné (aucun `status.json`)
- Bloquants / pièges : dist.pem (clé privée de signature d'extension) est versionné dans un dépôt poussé sur GitHub : celui qui l'obtient peut publier une mise à jour signée de la même extension. À retir; Deux manifest.json : celui de la racine (permissions réduites, référence src/contentScript.tsx) et celui de public/ (permissions complètes, référence .js). C'est public/manifest.js; src/background.js versionné à côté de background.ts : artefact de build à ne pas éditer (risque de divergence).

## Stack

Chrome MV3, React 18, TypeScript, Vite 5, Tailwind 3, youtube-transcript

## Commandes

```bash
Aucun test automatisé ; npm run lint (ESLint)
npm run build puis charger dist/ en unpacked dans chrome://extensions
```

## Décisions à respecter

- non renseigné (aucune ADR)

## Problèmes connus

- dist.pem (clé privée de signature d'extension) est versionné dans un dépôt poussé sur GitHub : celui qui l'obtient peut publier une mise à jour signée de la même extension. À retir
- Deux manifest.json : celui de la racine (permissions réduites, référence src/contentScript.tsx) et celui de public/ (permissions complètes, référence .js). C'est public/manifest.js
- src/background.js versionné à côté de background.ts : artefact de build à ne pas éditer (risque de divergence).

## En cours / à venir

- Inventaire exhaustif avec état FAIT / EN CHANTIER / À VENIR / MOCK et une preuve par ligne. Une note par feature complexe si utile.

## Derniers changements

- ba3c09d 2026-11-19 docs(fiche): revue du 2026-11-19
- bf69d97 2026-09-19 docs: structure standard du dossier docs
- ac891eb 2026-09-19 docs: fiche projet du vault DevBrain (role, ports, etat, diagnostic)
- 81f1fd2 2025-02-07 feat: test paste top openai
- 5792013 2025-02-07 feat:code optimization

## Références

- `FICHE.md` — présentation, démarrage, diagnostic
- `RUNBOOK.md` — absent
- `decisions/` — ADR (lecture seule via MCP)
- `bugs/`, `features/`, `architecture/` — détail
