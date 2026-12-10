# Étape 0 - Les fondations

Un beau site part de bonnes fondations : les vraies images du client, sa charte, ses inspirations, et un fichier `CLAUDE.md` très carré dans le dossier du site. C'est lui qui empêche Claude de dévier, aujourd'hui et à chaque modification future. Cette étape les vérifie ou les crée, puis installe les skills design.

## 1. La boîte à assets (la même que dans Artefact OS)

Elle vit dans `Cerveau-IA/ressources/` dans les Documents du client (Mac : `~/Documents/Cerveau-IA/ressources/`, Windows : `<Documents>\Cerveau-IA\ressources\`).

```
Cerveau-IA/ressources/
  marque/         logo (PNG fond transparent si possible) + charte.md
  photos/         un sous-dossier par client ou projet + INDEX.md
  inspirations/   captures des sites aimés + INDEX.md
```

- **Vérifie ce qui existe** (Mac : `ls -R ~/Documents/Cerveau-IA/ressources 2>&1` ; Windows : `Get-ChildItem -Recurse "<Documents>\Cerveau-IA\ressources"`). Si le client a fait Artefact OS ou Setup IA, la boîte est déjà là : lis `marque/charte.md` et `photos/INDEX.md`, et ne repose aucune question déjà réglée.
- **Demande l'accord**, puis crée ce qui manque (`marque/`, `photos/`, `inspirations/`).
- **La charte.** Si `marque/charte.md` manque, copie `modeles/charte.md` dedans et remplis-le avec le client, une question à la fois : couleur principale (code si possible), couleur secondaire, fond, texte, police des titres, police du texte, fichiers de logo, tutoiement ou vouvoiement, trois mots sur son style, mots à éviter. S'il ne connaît pas un code couleur, lis-le sur son site actuel (public) et fais-le confirmer.
- **Le logo.** Le client le glisse dans `marque/`. Vérifie qu'il y est. Pas de logo : écris « pas de logo : nom écrit en lettres » dans `charte.md`.
- **Les photos.** Si `photos/INDEX.md` manque, copie `modeles/photos-INDEX.md`. Demande 5 à 10 photos (lui, son équipe, ses réalisations). Renomme-les avec un nom qui dit ce qu'on voit, après son accord, et une ligne par photo dans `INDEX.md` : fichier, ce qu'on voit, où l'utiliser, accord (oui ou non). Une personne reconnaissable sans accord écrit : la photo n'est jamais utilisée.
- **Les inspirations.** Demande 3 à 5 sites qu'il aime (dans son métier ou pas), et ce qu'il aime dans chacun (le titre, les couleurs, une animation, l'ordre des sections). Copie `modeles/inspirations-INDEX.md` dans `inspirations/INDEX.md` et remplis une ligne par site. Il peut glisser des captures dans `inspirations/`. Propose-lui aussi de parcourir 21st.dev et de noter les composants qui lui plaisent. On s'inspire d'une structure, jamais d'un contenu ni d'un code copié.

## 2. Le dossier du site et son `CLAUDE.md`

- Avec l'accord du client, crée `~/Documents/mon-site/` (Windows : `<Documents>\mon-site\`) et `mon-site/contenu/`.
- Copie `modeles/CLAUDE-site.md` dans `mon-site/CLAUDE.md`. Remplis tout de suite la partie « Marque » à partir de `charte.md`. Les autres parties se remplissent à la fin des étapes 1, 2, 3 et 6 : à chaque fois, remplace les crochets concernés et montre le passage au client.
- Ce fichier est la règle du site. À chaque modification future, Claude le relit en premier. Il reste court, précis, sans phrase vague.

## 3. Les skills design

Demande l'accord du client, puis installe ces trois skills. Vérifie d'abord dans la documentation officielle de Claude Code la commande à jour pour ajouter un plugin. Si tu ne peux pas lancer l'installation toi-même, donne au client les deux commandes à taper dans la zone de message, une par une, et attends qu'il te dise que c'est fait.

| Skill | Pour quoi | Installation |
|---|---|---|
| `frontend-design` (Anthropic) | Construire des pages qui ont de la personnalité, pas un rendu générique | `/plugin install frontend-design@claude-plugins-official` |
| UI UX Pro Max | Une banque de styles, de palettes et de duos de polices, plus les règles UX | `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` puis `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill` |
| Impeccable | Critiquer, auditer et polir une page déjà faite : hiérarchie, espacements, typographie, accessibilité | `/plugin marketplace add pbakaus/impeccable` puis `/plugin install impeccable@impeccable` |

Les composants de 21st.dev se choisissent sur le site 21st.dev (aperçu, puis adaptation aux couleurs et polices du client). Le serveur 21st.dev pour Claude est optionnel : propose-le seulement si le client veut que Claude cherche lui-même les composants.

## Preuve à montrer

- La liste des fichiers de `marque/`, `photos/` et `inspirations/`.
- Le contenu de `charte.md` et de `inspirations/INDEX.md`.
- La partie « Marque » de `mon-site/CLAUDE.md`.
- La liste des skills installés.

## Validée quand

- `charte.md` est rempli (couleurs, polices, ton, logo ou « pas de logo »), sans crochet restant.
- Chaque photo a sa ligne dans `INDEX.md` avec l'accord rempli, ou le client a dit qu'il n'a pas de photo.
- `inspirations/INDEX.md` a au moins 3 sites, avec ce que le client aime dans chacun.
- `mon-site/CLAUDE.md` existe et sa partie « Marque » est remplie.
- Les trois skills sont installés, ou le client a dit non à l'un d'eux (noté dans `progression.md`).
- Le client a dit oui.

Mets à jour `progression.md` : étape 0 validée, avec la date et les chemins. Annonce l'étape 1.
