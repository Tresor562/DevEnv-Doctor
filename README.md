# DevEnv Doctor

**Auteur : Trésor HONTONNOU**

DevEnv Doctor aide à diagnostiquer rapidement les incompatibilités d’environnement et de dépendances à partir d’un `package.json`.

## MVP livré
- Analyse JSON locale
- Comptage dependencies/devDependencies
- Détection des dépendances dupliquées
- Détection de versions flottantes (`*`, `latest`)
- Vérification simple de cohérence React / React DOM
- Lecture du champ `engines.node`

Aucune donnée saisie n’est envoyée par le prototype.

## Production
Ajouter analyse lockfile, règles de compatibilité versionnées, matrice OS/runtime, rapport partageable expurgé et tests automatisés.

Créé par **Trésor HONTONNOU (@Tresor562)**.