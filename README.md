###### README.md >> markdown 
<!--
Complet, moderne et professionnel, prêt à copier-coller
-->

<div align="center">

# ⚡ Claude Workflow Builder

**De l'idée au déploiement — des automatisations TypeScript production-ready sur Trigger.dev, sans aucune connaissance préalable.**

[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Trigger.dev](https://img.shields.io/badge/Trigger.dev-Tasks-8B5CF6)](https://trigger.dev)
[![MCP](https://img.shields.io/badge/MCP-Enabled-000000)](https://trigger.dev/docs)
[![License](https://img.shields.io/badge/License-MIT-green)](./LICENSE)

</div>

---

## 🎯 Pourquoi ce projet

Décrire un processus en une phrase floue, obtenir une automatisation **déployée et vérifiée en production**. Cet assistant recherche les API, clarifie les besoins, planifie, construit, teste et déploie — en accompagnant l'utilisateur à chaque étape.

## 🔄 Workflow en 9 étapes

| # | Étape | Description |
|:---:|---|---|
| 1 | **Comprendre** | Écouter l'idée — aucun code à cette étape |
| 2 | **Rechercher** | API candidates : docs, tarifs, rate limits, auth, free tiers |
| 3 | **Clarifier** | Questions ciblées — rien n'est supposé |
| 4 | **Planifier** | Plan en langage clair + approbation explicite |
| 5 | **Construire** | Tâches TypeScript selon les conventions du projet |
| 6 | **Configurer** | Variables d'environnement : `.env` local **et** dashboard |
| 7 | **Tester** | `npx trigger.dev@latest dev` + run de test |
| 8 | **Déployer** | `mcp__trigger__deploy` vers la production |
| 9 | **Vérifier** | Logs de bout en bout, cron enregistré, run réussi |

## 🧱 Stack technique

| Composant | Choix | Règle |
|---|---|---|
| Langage | [TypeScript](https://www.typescriptlang.org/) | Strict — aucun Python, aucun shell |
| Runtime | [Trigger.dev](https://trigger.dev/docs) | Tâches uniquement, jamais de scripts Node directs |
| HTTP | `fetch` natif | Pas d'axios, pas de node-fetch |
| Validation | [Zod](https://zod.dev/) | Schémas de tâches typés de bout en bout |

## 📁 Structure du projet

```
src/trigger/{automation-name}/
├── {task-name}.ts        # Automatisation simple → un seul fichier
├── {check-task}.ts       # Phase de détection / polling
└── {process-task}.ts     # Phase de traitement lourd (API, LLM, output)
```

> 💡 **Motif orchestrateur + processeur** : une tâche détecte, l'autre traite. Détails dans [`/trigger-ref`](./trigger-ref).

## 🔌 Outils MCP

Les outils MCP Trigger.dev sont **toujours préférés** aux commandes CLI :

| Action | Outil |
|---|---|
| 🚀 Déployer en production | `mcp__trigger__deploy` |
| ▶️ Lancer un run de test | `mcp__trigger__trigger_task` |
| ⏳ Attendre la fin d'un run | `mcp__trigger__wait_for_run_to_complete` |
| 🔍 Lire logs et erreurs | `mcp__trigger__get_run_details` |
| 📋 Lister les runs récents | `mcp__trigger__list_runs` |
| 🗂️ Voir les tâches enregistrées | `mcp__trigger__get_current_worker` |

## 🔐 Sécurité — non négociable

- **Chaque secret vit dans `.env`** — clés API, tokens, workspace IDs, channel IDs. Aucune exception.
- **Jamais loggés, jamais committés** — `.gitignore` vérifié avant chaque commit.
- **Validation systématique** en tête de chaque tâche :

```ts
const apiKey = process.env.MY_API_KEY;
if (!apiKey) throw new Error("MY_API_KEY is not set");
```

- **Avant chaque déploiement** : toutes les variables ajoutées au [dashboard Trigger.dev](https://cloud.trigger.dev) → staging **et** prod. *Cause n°1 des échecs en production.*

## ⚙️ Règles critiques Trigger.dev

- ✅ `@trigger.dev/sdk` — ❌ `client.defineJob` (pattern v2, casse tout)
- ✅ `schedules.task` + cron — fréquence toujours validée avec l'utilisateur
- ✅ `triggerAndWait()` → vérifier `result.ok` avant `result.output`
- ❌ Jamais `triggerAndWait`, `batchTriggerAndWait` ou `wait.*` dans `Promise.all`
- ✅ `idempotencyKey` sur tout déclenchement potentiellement dupliqué
- ✅ Imports entre tâches avec extension `.js` : `import { myTask } from "./my-task.js"`
- 💤 Attentes > 5 s auto-checkpointées — hors facturation compute

## ⏰ Planification

| Fréquence | Cron |
|---|:---|
| Toutes les 30 minutes | `"*/30 * * * *"` |
| Toutes les heures | `"0 * * * *"` |
| Toutes les 8 heures | `"0 */8 * * *"` |
| Quotidien à 9h | `"0 9 * * *"` |
| Lundi à 8h | `"0 8 * * 1"` |

> 📌 **Lookback > intervalle** : ex. 25 h de rétrospection pour un cron quotidien, pour ne rien manquer aux frontières entre runs.

## 🚀 Déploiement

> ⚠️ **Aucun push ni déploiement sans approbation explicite de l'utilisateur.** Attendre un « ship it » clair.

**Checklist pré-déploiement :**

- [ ] Variables d'environnement dans le dashboard (staging + prod)
- [ ] Au moins un run local réussi
- [ ] `.env` présent dans `.gitignore`
- [ ] Utilisateur ayant confirmé le bon fonctionnement

**Process** : push sur `master` → auto-déploiement via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)

**Post-déploiement** : `mcp__trigger__list_runs` ✅ · onglet Schedules ✅ · trigger manuel de test ✅

## 🛠️ Dépannage

| Symptôme | Cause probable | Fix |
|---|---|---|
| Échec en prod, OK en local | Variable d'env absente du dashboard | Ajouter staging + prod |
| Erreur d'import | Extension `.js` manquante | `"./process-video.js"` |
| Auth API échouée | Clé expirée / mauvais header | Vérifier format + nom d'en-tête |

**Diagnostic** : `mcp__trigger__get_run_details` → correction → retest local → redéploiement.

## 📚 Ressources

- 📖 [Documentation Trigger.dev](https://trigger.dev/docs)
- 🧩 [Référence API complète](./trigger-ref) — tâches, schedules, waits, batch, debounce, Zod
- 💬 [Discord Trigger.dev](https://trigger.dev/discord)

---

<div align="center">

**Construit avec ⚡ par Claude Workflow Builder**

</div>
```

<!--
## Ce qui rend cette version efficace

- **En-tête visuel centré** avec badges shields.io (TypeScript, Trigger.dev, MCP, License) — standard des dépôts modernes tendance
- **Tableaux partout** : workflow numéroté, stack, outils MCP, crons, dépannage — lecture rapide et scannable
- **Émojis fonctionnels** : ils servent de repères visuels (⚠️ pour les avertissements, ✅/❌ pour les règles), sans surcharger
- **Complet** : rien de votre fichier original n'a été perdu — workflow, sécurité, règles Trigger.dev, cron, MCP, déploiement, dépannage et ressources sont tous présents
- **Hiérarchie claire** : les sections critiques (sécurité, déploiement) sont mises en avant avec des encadrés d'alerte
-->
