# Étape 4 - Le design

## Tu fais

- Cherche la boîte à assets du client : `Cerveau-IA/ressources/marque/` (logo, `charte.md` avec couleurs, polices, ton) et `Cerveau-IA/ressources/photos/` (photos décrites dans `INDEX.md`). Si elle existe, tu l'utilises : les vraies images du client passent avant tout. Si elle n'existe pas, demande-lui son logo, ses couleurs et ses photos. Sans photo, le site se fait avec des formes, des dégradés et du texte : jamais d'image inventée, jamais de faux logo (écris le nom en lettres).
- Seulement des photos du client, ou avec l'accord des personnes photographiées.
- Installe, avec l'accord du client et en cherchant les instructions officielles à jour :
  - le skill `frontend-design` (hiérarchie, espacements, typographie) ;
  - le serveur 21st.dev (composants déjà beaux et animés : sections du haut, cartes, fonds). Cherche d'abord un composant, choisis-le en regardant l'aperçu, puis adapte-le aux couleurs et aux polices du client.
  - UI UX Pro Max (dépôt `nextlevelbuilder/ui-ux-pro-max-skill`) seulement si le client veut une banque de palettes et de duos de polices.
- Applique le design section par section, dans l'ordre de `structure.md`, en commençant par la section du haut.
- Règles de design :
  - 2 polices au maximum (une pour les titres, une pour le texte), 3 couleurs principales.
  - Le bouton unique garde la même couleur et la même forme partout.
  - Texte lisible : corps à 16 px minimum, contraste suffisant.
  - Les animations servent le message : apparition au défilement, un compteur, un tracé. Jamais plus d'une animation qui bouge en même temps sur l'écran.
  - Prévois `prefers-reduced-motion` pour chaque animation.
- Montre le rendu sur ordinateur et sur téléphone à chaque section. Un site se juge d'abord sur téléphone.

## Validée quand

- Chaque page est stylée, sur ordinateur et sur téléphone (largeur 390 px), sans défilement horizontal.
- Les images utilisées viennent toutes de la boîte à assets du client ou de lui directement.
- Le client a vu le rendu de l'accueil, ordinateur et téléphone, et a dit « ok ».
- `npm run build` passe.
