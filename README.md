# Site interne du groupe 2C2I – BETA Strasbourg

Proposition de site pour le groupe, sur le modèle d'un site de séminaire interne. Aucun membre du groupe n'y est nommé.

## Les fichiers

| Fichier | Page | Contenu |
|---|---|---|
| `index.html` | Accueil | Prochaines séances, présentation, thèmes |
| `programme.html` | Programme | Séminaire interne par format, calendrier du SAM, autres rendez-vous |
| `infos.html` | Infos pratiques | Formats, lieu, comment proposer une présentation, contact |
| `ressources.html` | Ressources | Supports présentés, liens utiles |
| `style.css` | (mise en forme) | Couleurs, polices, tableaux |
| `supports/` | (fichiers) | PDF des slides à mettre en lien |

## Tester le site sur son ordinateur

1. Ouvrir le dossier `site_2c2i` dans le Finder.
2. Double-cliquer sur `index.html` : le site s'ouvre dans le navigateur.
3. Naviguer avec le menu du haut. Rien n'est en ligne à ce stade.

## Modifier une page

1. Ouvrir le fichier `.html` dans un éditeur de texte (VS Code par exemple).
2. Changer le texte entre les balises. Les passages à compléter sont entourés de `<span class="a-completer">...</span>`.
3. Enregistrer, puis recharger la page dans le navigateur.

## Mettre le site en ligne avec GitHub Pages

1. Créer un compte sur https://github.com.
2. Créer un dépôt public, par exemple `sem-2c2i`.
3. Dans le dépôt : « Add file » puis « Upload files », glisser tout le contenu de ce dossier, puis « Commit changes ».
4. Dans « Settings » puis « Pages » : choisir « Deploy from a branch », branche `main`, dossier `/ (root)`, puis « Save ».
5. Attendre une à deux minutes. Le site est à l'adresse `https://<nom-du-compte>.github.io/sem-2c2i/`.

Un site GitHub Pages gratuit est accessible à toute personne qui a l'adresse. Les pages demandent aux moteurs de recherche de ne pas les référencer, mais ce n'est pas une protection : ne pas y mettre le lien du tableau d'inscription ni de données nominatives.
