SOP : Déploiement en production (tout en un)
Procédure complète de déploiement des tâches Trigger.dev, avec le workflow GitHub Actions inclus. Voir aussi CLAUDE.md pour les règles générales.
Règle absolue : aucun push sur main ni déploiement sans l'approbation explicite de l'utilisateur (« pousse », « déploie », « ship it »). Un push sur main déclenche le déploiement en production.
1. Avant de déployer
�Variables d'environnement ajoutées au tableau de bord Trigger.dev, en staging et en production
�Au moins une exécution locale réussie (npx trigger.dev@4.4.0 dev)
�.env présent dans .gitignore, aucun secret dans le code
�L'utilisateur a confirmé que l'automatisation fonctionne et approuvé le déploiement
�OIDC : Trusted publishing activé (Trigger.dev, Security, Trusted publishing) pour ce dépôt et la production
�Mode token uniquement : secret GitHub TRIGGER_ACCESS_TOKEN créé
2. Mise en place (une seule fois)
OIDC (par défaut, sans clé stockée)
Dans le tableau de bord Trigger.dev, ouvrir Security, Trusted publishing.
Saisir l'organisation (ou le compte) GitHub et le nom du dépôt.
Activer chaque environnement à déployer, ici la production.
Clé API (secours)
Créer une clé API pour l'environnement de production dans Trigger.dev.
Sur GitHub : Settings, Secrets and variables, Actions, New repository secret.
Nom : TRIGGER_ACCESS_TOKEN, valeur : la clé. Ne jamais la mettre dans le dépôt.
Workflow GitHub Actions
Créer .github/workflows/deploy.yml :
name: Deploy to Trigger.dev (prod)

on:
  push:
    branches:
      - main
  workflow_dispatch:
    inputs:
      auth_method:
        description: "Méthode d'authentification"
        type: choice
        options:
          - oidc
          - token
        default: oidc

permissions:
  contents: read
  id-token: write

env:
  AUTH_METHOD: ${{ inputs.auth_method || 'oidc' }}

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Use Node.js 24.x
        uses: actions/setup-node@v4
        with:
          node-version: "24.x"

      - name: Install dependencies
        run: npm install

      - name: Deploy (OIDC)
        if: env.AUTH_METHOD == 'oidc'
        run: npx trigger.dev@4.4.0 deploy --auth-method oidc --native-build --env prod

      - name: Deploy (clé API)
        if: env.AUTH_METHOD == 'token'
        env:
          TRIGGER_ACCESS_TOKEN: ${{ secrets.TRIGGER_ACCESS_TOKEN }}
        run: npx trigger.dev@4.4.0 deploy --env prod --external-id ${{ github.sha }}
3. Choisir la méthode de déploiement
4. Déployer
Committer les changements (jamais de secret).
Obtenir l'approbation explicite de l'utilisateur.
Pousser sur main, ou lancer le workflow manuellement.
Suivre l'exécution dans l'onglet Actions de GitHub.
5. Vérifier après le déploiement
�mcp__trigger__list_runs : la première exécution a réussi
�Tâches planifiées : le cron apparaît dans l'onglet Schedules du tableau de bord
�Déclenchement de test manuel (tableau de bord ou mcp__trigger__trigger_task)
�Journaux consultés avec mcp__trigger__get_run_details
6. En cas d'échec
Diagnostic : mcp__trigger__get_run_details, correction, retest local, redéploiement.
