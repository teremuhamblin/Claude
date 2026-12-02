# ⚡ Source

Code des automatisations : une tâche Trigger.dev par fichier TypeScript.

```text
src/trigger/{automation-name}/
├── {task-name}.ts      # Automatisation simple
├── {check-task}.ts     # Détection / polling
└── {process-task}.ts   # Traitement lourd
```

## Règles essentielles

- TypeScript strict, `fetch` natif, validation avec Zod.
- Secrets dans `.env` uniquement, jamais dans le code.
- Imports entre tâches avec l'extension `.js`.

Détails : [`references/trigger-ref.md`](../references/trigger-ref.md) et [README principal](../README.md).
