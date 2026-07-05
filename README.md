# Site vitrine GestScol

Page de présentation commerciale pour l'outil de gestion scolaire.

## Déploiement GitHub Pages

Le site est hebergé sur GitHub Pages à l'adresse :
`https://amsclaw.github.io/gestscol-vitrine/`

### Procédure de mise à jour

1. Modifier `index.html`
2. Commiter et pusher sur GitHub
3. GitHub Pages déploie automatiquement

### Pour recréer le repo et déployer

```bash
# Créer un nouveau repo GitHub nommé "gestscol-vitrine"
# Puis :
cd /chemin/vers/site-vitrine-produit
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/amsClaw/gestscol-vitrine.git
git branch -M main
git push -u origin main

# Aller dans Settings > Pages > source: main, / (root)

# Puis autoriser le flux public sur le repo :
# Settings > Actions > General > Allow all actions and reusable workflows
```

Le site sera accessible à : `https://amsclaw.github.io/gestscol-vitrine/`
