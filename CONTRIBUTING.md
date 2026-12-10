# Comment travailler sur Pharix

## Les 5 règles

1. **Personne ne travaille directement sur `main` ou `develop`.**
2. Chaque tâche a **sa propre branche**, créée depuis `develop`.
3. Le nom de la branche contient **le numéro du ticket Jira** : `nom/PHA-12-description`.
4. Chaque commit commence par **le numéro du ticket** : `PHA-12: ajoute le formulaire`.
5. Avant de fusionner, **un autre membre relit** ta Pull Request.

## Les 4 étapes d'une tâche

### **1. Créer ma branche**

```bash
git checkout develop
git pull origin develop
git checkout -b nom/PHA-12-description
```

### **2. Travailler et sauvegarder**

```bash
git add .
git commit -m "PHA-12: ajoute le formulaire"
```

### **3. Envoyer mon travail**

```bash
git push origin nom/PHA-12-description
```

**4. Demander la relecture**
Sur GitHub, clique sur **Compare & pull request**, vérifie que la base est `develop`, écris un titre (`PHA-12: formulaire`), puis demande à un coéquipier de relire. Colle le lien dans le ticket Jira et passe-le en **Revue en cours**. Quand il approuve, clique sur **Merge**.

## À ne jamais faire

- Mettre un mot de passe ou un fichier `.env` dans GitHub.
- Pousser directement sur `main` ou `develop`.
- Résoudre un conflit Git tout seul sans demander : écris dans Teams.

## Besoin d'aide ?

Demande dans le canal Technique de Teams.
