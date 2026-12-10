# Étape 4 - Le design

## Tu fais

- Cherche la boîte à assets du client : `Cerveau-IA/ressources/marque/` (logo, `charte.md` avec couleurs, polices, ton) et `Cerveau-IA/ressources/photos/` (photos décrites dans `INDEX.md`). Si elle existe, tu l'utilises : les vraies images du client passent avant tout. Si elle n'existe pas, demande-lui son logo, ses couleurs et ses photos. Sans photo, le site se fait avec des formes, des dégradés et du texte : jamais d'image inventée, jamais de faux logo (écris le nom en lettres).
- Seulement des photos du client, ou avec l'accord des personnes photographiées.
- Relis `mon-site/CLAUDE.md` (marque et règles de design) et `Cerveau-IA/ressources/inspirations/INDEX.md` avant de commencer.
- Utilise les skills installés à l'étape 0 :
  - UI UX Pro Max d'abord, pour confirmer la palette et le duo de polices à partir de la charte et des inspirations. Propose 2 directions au client, il en choisit une. Si elle change la charte, mets à jour `charte.md` et `CLAUDE.md` avec son accord ;
  - `frontend-design` pour construire chaque section ;
  - 21st.dev pour les composants (sections du haut, cartes, fonds) : choisis sur l'aperçu, puis adapte aux couleurs et polices du client.
- Applique le design section par section, dans l'ordre de `structure.md`, en commençant par la section du haut.
- Règles de design :
  - 2 polices au maximum (une pour les titres, une pour le texte), 3 couleurs principales.
  - Le bouton unique garde la même couleur et la même forme partout.
  - Texte lisible : corps à 16 px minimum, contraste suffisant.
  - Les animations servent le message : apparition au défilement, un compteur, un tracé. Jamais plus d'une animation qui bouge en même temps sur l'écran.
  - Prévois `prefers-reduced-motion` pour chaque animation.
- Montre le rendu sur ordinateur et sur téléphone à chaque section. Un site se juge d'abord sur téléphone.
- Quand toutes les pages sont stylées, lance Impeccable en mode critique sur l'accueil et une page d'offre : hiérarchie, espacements, typographie, contraste, accessibilité, téléphone. Corrige ce qu'il relève, avec l'accord du client, et montre l'avant et l'après.

## Validée quand

- Chaque page est stylée, sur ordinateur et sur téléphone (largeur 390 px), sans défilement horizontal.
- Les images utilisées viennent toutes de la boîte à assets du client ou de lui directement.
- La critique Impeccable est faite sur l'accueil et une page d'offre, et ses points sont corrigés ou notés avec la raison.
- Le client a vu le rendu de l'accueil, ordinateur et téléphone, et a dit « ok ».
- `npm run build` passe.
