# Étape 3 - La structure des pages et la section du haut

Fichiers produits : `mon-site/contenu/structure.md` et le projet Next.js dans `mon-site`

## Tu fais

- Ouvre `exemples/maquette/index.html` de ce dépôt dans le navigateur et montre-la au client. Clique sur « Voir les annotations » : chaque section explique son rôle. Demande-lui ce qu'il garde, ce qu'il change.
- Écris `structure.md` : la liste des pages avec leur adresse, et pour chaque page l'ordre des sections.
- Prépare le projet, avec l'accord du client : Next.js avec Tailwind dans `mon-site`. L'outil de création refuse un dossier déjà rempli : crée le projet dans un dossier temporaire, puis déplace-le dans `mon-site` sans toucher à `CLAUDE.md` ni à `contenu/`. Projet en pages statiques (export statique), une structure propre, une page d'accueil pour commencer. Pour tout ce qui touche au référencement (titres, sitemap, robots), lis la documentation de la version de Next.js installée dans `node_modules/next/dist/docs/` avant d'écrire du code : les conventions changent d'une version à l'autre.
- Découpe chaque section de la maquette en composant simple : un composant = une section.

## La section du haut (le hero)

C'est ce qu'on voit sans faire défiler. Elle décide en 3 secondes si on reste. Elle contient quatre choses et rien d'autre :

1. Une promesse en une phrase : le résultat pour la cible, avec un chiffre réel si possible.
2. Une phrase de précision : qui tu es, où.
3. Un seul bouton, avec sa promesse (« Réserver un diagnostic de 30 minutes »). Un seul. Un deuxième bouton n'est justifié que s'il y a deux publics différents, un bouton par public.
4. Une preuve visible tout de suite : un chiffre, des logos clients, une mesure.

L'animation raconte la promesse, elle ne décore pas. Quatre secondes au plus, qui ne bloquent pas la lecture. Elle s'arrête pour les personnes qui ont réglé leur appareil sur « réduire les animations » (`prefers-reduced-motion`). Pas de carrousel, pas de vidéo qui démarre seule avec du son, pas de grosse image qui ralentit le chargement.

## Les autres sections de l'accueil

Preuves (chiffres), offres (3 blocs maximum), méthode (3 ou 4 étapes), cas clients chiffrés, FAQ, bouton final, pied de page légal. L'ordre de la maquette est l'ordre à garder.

## Pour finir

- Complète la partie « 4. Les pages » de `mon-site/CLAUDE.md` et montre-la au client.

## Validée quand

- `structure.md` liste toutes les pages et leurs sections.
- Le client a vu la maquette et validé l'ordre des sections de son accueil.
- `npm run build` passe dans `mon-site` et la page d'accueil s'affiche en local, avec le texte de l'étape 2 et sans style.
