<div align="center">

# ⚡ Claude
***Workflow Builder***

**De l'idée au déploiement : des automatisations TypeScript prêtes pour la production sur Trigger.dev, sans aucune connaissance préalable.**

---

[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-000000?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Trigger.dev](https://img.shields.io/badge/Trigger.dev-Tasks-000000)](https://trigger.dev)
[![MCP](https://img.shields.io/badge/MCP-Enabled-000000)](https://trigger.dev/docs)
[![License](https://img.shields.io/badge/License-Apache--2.0-000000)](./LICENSE)

</div>

---

## 🎯 Pourquoi ce projet

Décrivez un processus en une phrase floue et obtenez une automatisation **déployée et vérifiée en production**. Cet assistant recherche les API, clarifie les besoins, planifie, construit, teste et déploie, en accompagnant l'utilisateur à chaque étape.

## 🚀 Démarrage rapide

1. Clonez le dépôt et ouvrez-le avec Claude Code.
2. Vérifiez que `.mcp.json` est à la racine : Claude Code propose alors d'activer le serveur Trigger.dev.
3. Contrôlez la connexion avec la commande `/mcp`.
4. Décrivez votre automatisation : l'assistant suit le workflow en 9 étapes.

## 🔄 Workflow en 9 étapes

| # | Étape | Description |
|:---:|---|---|
| 1 | **Comprendre** | Écouter l'idée, sans code à cette étape |
| 2 | **Rechercher** | API candidates : docs, tarifs, rate limits, auth, free tiers |
| 3 | **Clarifier** | Questions ciblées, rien n'est supposé |
| 4 | **Planifier** | Plan en langage clair et approbation explicite |
| 5 | **Construire** | Tâches TypeScript selon les conventions du projet |
| 6 | **Configurer** | Variables d'environnement : `.env` local **et** dashboard |
| 7 | **Tester** | `npx trigger.dev@4.4.0 dev` et run de test |
| 8 | **Déployer** | `mcp__trigger__deploy` ou GitHub Actions |
| 9 | **Vérifier** | Logs de bout en bout, cron enregistré, run réussi |

## 🧱 Stack technique

| Composant | Choix | Règle |
|---|---|---|
| Langage | [TypeScript](https://www.typescriptlang.org/) | Strict : aucun Python, aucun shell |
| Runtime | [Trigger.dev](https://trigger.dev/docs) | Tâches uniquement, jamais de scripts Node directs |
| HTTP | `fetch` natif | Pas d'axios, pas de node-fetch |
| Validation | [Zod](https://zod.dev/) | Schémas de tâches typés de bout en bout |

## 📁 Structure du dépôt

```text
.
├── CLAUDE.md                    # Instructions principales chargées par Claude Code
├── .mcp.json                    # Serveur MCP Trigger.dev
├── .github/workflows/
│   └── deploy.yml               # Déploiement mixte (OIDC par défaut, clé API en option)
├── README.md
├── LICENSE
├── docs/                        # Documentation pour les humains
├── references/
│   ├── trigger-ref.md           # Référence API Trigger.dev
│   └── sops/
│       ├── config-assistant.md  # Prompt d'initialisation de l'assistant
│       └── deploy.md            # Procédure de déploiement complète
└── src/trigger/{automation-name}/
    ├── {task-name}.ts           # Automatisation simple : un seul fichier
    ├── {check-task}.ts          # Phase de détection / polling
    └── {process-task}.ts        # Phase de traitement lourd (API, LLM, sortie)
```

> 💡 **Motif orchestrateur + processeur** : une tâche détecte, l'autre traite. Détails dans [`references/trigger-ref.md`](./references/trigger-ref.md).

## 🔌 Configuration MCP

Le serveur MCP est déclaré dans [`.mcp.json`](./.mcp.json), à la racine du projet. Le fichier doit porter ce nom exact, avec le point initial.

```json
{
  "mcpServers": {
    "trigger": {
      "command": "npx",
      "args": ["-y", "trigger.dev@4.4.0", "mcp"]
    }
  }
}
```

- La version de `trigger.dev` est figée sur `4.4.0` : elle doit correspondre à celle du SDK du projet.
- Au premier lancement, Claude Code demande d'approuver le serveur.
- Une authentification Trigger.dev peut être demandée : suivez les instructions du terminal.
- Aucun secret ne doit figurer dans ce fichier. Utilisez `${VARIABLE}` si besoin.

## 🧰 Outils MCP

Les outils MCP Trigger.dev sont **toujours préférés** aux commandes CLI :

| Action | Outil |
|---|---|
| 🚀 Déployer en production | `mcp__trigger__deploy` |
| ▶️ Lancer un run de test | `mcp__trigger__trigger_task` |
| ⏳ Attendre la fin d'un run | `mcp__trigger__wait_for_run_to_complete` |
| 🔍 Lire logs et erreurs | `mcp__trigger__get_run_details` |
| 📋 Lister les runs récents | `mcp__trigger__list_runs` |
| 🗂️ Voir les tâches enregistrées | `mcp__trigger__get_current_worker` |

## 🔐 Sécurité : non négociable

- **Chaque secret vit dans `.env`** : clés API, tokens, workspace IDs, channel IDs. Aucune exception.
- **Jamais loggés, jamais committés** : `.gitignore` vérifié avant chaque commit.
- **Validation systématique** en tête de chaque tâche :

```ts
const apiKey = process.env.MY_API_KEY;
if (!apiKey) throw new Error("MY_API_KEY is not set");
```

- **Avant chaque déploiement** : toutes les variables ajoutées au [dashboard Trigger.dev](https://cloud.trigger.dev), en staging **et** en prod. *Cause n°1 des échecs en production.*
- **Dépôt public** : `CLAUDE.local.md`, `.env` et les données personnelles restent hors de git.
- **CI sans clé stockée** : le déploiement utilise OIDC par défaut, donc aucun token n'est enregistré dans GitHub.

## ⚙️ Règles critiques Trigger.dev

- ✅ `@trigger.dev/sdk` : ❌ `client.defineJob` (pattern v2, casse tout)
- ✅ `schedules.task` + cron : fréquence toujours validée avec l'utilisateur
- ✅ `triggerAndWait()` : vérifier `result.ok` avant `result.output`
- ❌ Jamais `triggerAndWait`, `batchTriggerAndWait` ou `wait.*` dans `Promise.all`
- ✅ `idempotencyKey` sur tout déclenchement potentiellement dupliqué
- ✅ Imports entre tâches avec l'extension `.js` : `import { myTask } from "./my-task.js"`
- 💤 Attentes > 5 s auto-checkpointées, hors facturation compute

## ⏰ Planification

| Fréquence | Cron |
|---|:---|
| Toutes les 30 minutes | `"*/30 * * * *"` |
| Toutes les heures | `"0 * * * *"` |
| Toutes les 8 heures | `"0 */8 * * *"` |
| Quotidien à 9h | `"0 9 * * *"` |
| Lundi à 8h | `"0 8 * * 1"` |

> 📌 **Lookback > intervalle** : par exemple 25 h de rétrospection pour un cron quotidien, pour ne rien manquer aux frontières entre runs.

## 🚀 Déploiement

> ⚠️ **Aucun push ni déploiement sans approbation explicite de l'utilisateur.** Attendre un « ship it » clair. Un push sur `main` déclenche le déploiement en production.

Le workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) est mixte :

| Déclencheur | Authentification | Usage |
|---|---|---|
| Push sur `main` | OIDC (Trusted publishing) | Cas normal, sans clé stockée |
| Lancement manuel (Actions, Run workflow) | `oidc` ou `token` au choix | Secours avec `TRIGGER_ACCESS_TOKEN` |

**Prérequis :**

- **OIDC** : activer Trusted publishing dans Trigger.dev (Security, Trusted publishing) pour ce dépôt et la production.
- **Clé API** (mode `token` uniquement) : créer le secret GitHub `TRIGGER_ACCESS_TOKEN`.

**Checklist pré-déploiement :**

- [ ] Variables d'environnement dans le dashboard (staging + prod)
- [ ] Au moins un run local réussi
- [ ] `.env` présent dans `.gitignore`
- [ ] Utilisateur ayant confirmé le bon fonctionnement
- [ ] OIDC configuré (ou secret `TRIGGER_ACCESS_TOKEN` en mode `token`)

**Post-déploiement** : `mcp__trigger__list_runs` ✅ · onglet Schedules ✅ · trigger manuel de test ✅

Procédure détaillée avec le code du workflow : [`references/sops/deploy.md`](./references/sops/deploy.md).

## 🛠️ Dépannage

| Symptôme | Cause probable | Correctif |
|---|---|---|
| Échec en prod, OK en local | Variable d'env absente du dashboard | Ajouter en staging + prod |
| Erreur d'import | Extension `.js` manquante | `"./process-video.js"` |
| Auth API échouée | Clé expirée / mauvais header | Vérifier le format et le nom d'en-tête |
| Serveur MCP absent | Fichier nommé `mcp.json` ou mal placé | Renommer en `.mcp.json` à la racine, puis `/mcp` |
| Déploiement CI refusé | OIDC non configuré, secret absent ou `id-token: write` manquant | Voir [`deploy.md`](./references/sops/deploy.md) |

**Diagnostic** : `mcp__trigger__get_run_details`, correction, retest local, redéploiement.

## 📚 Ressources

- 📖 [Documentation Trigger.dev](https://trigger.dev/docs)
- 🧩 [Référence API complète](./references/trigger-ref.md) : tâches, schedules, waits, batch, debounce, Zod
- 🚀 [Procédure de déploiement](./references/sops/deploy.md)
- 🧭 [Prompt d'initialisation](./references/sops/config-assistant.md)
- 💬 [Discord Trigger.dev](https://trigger.dev/discord)

---

<div align="center">

**Construit avec ⚡ par Claude Workflow Builder**

</div>
