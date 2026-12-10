# [Nom de l'entreprise] - le site web

Ce fichier est la règle du site. Relis-le en entier avant toute modification. En cas de doute, il a raison.

## 1. L'entreprise (rempli à l'étape 1)

- Ce que l'entreprise fait, en une phrase : [phrase]
- Pour qui (la cible précise) : [cible]
- La promesse du site, en une phrase : [promesse]
- L'action principale du site (le seul bouton) : [par exemple « Réserver un diagnostic de 30 minutes »] vers [lien]
- Zone (ville, région, pays) : [zone]

## 2. Les sources de vérité (ne jamais écrire sans les relire)

| Quoi | Où |
|---|---|
| Brief | `contenu/brief.md` |
| Textes validés, page par page | `contenu/pages.md` |
| Pages et ordre des sections | `contenu/structure.md` |
| Charte (couleurs, polices, ton) | `~/Documents/Cerveau-IA/ressources/marque/charte.md` |
| Logo | `~/Documents/Cerveau-IA/ressources/marque/` |
| Photos et accords | `~/Documents/Cerveau-IA/ressources/photos/INDEX.md` |
| Inspirations | `~/Documents/Cerveau-IA/ressources/inspirations/INDEX.md` |

## 3. Marque (rempli à l'étape 0)

- Couleur principale : [code]
- Couleur secondaire : [code]
- Fond : [code]
- Texte : [code]
- Police des titres : [police]
- Police du texte : [police]
- Logo : [fichier, ou « nom écrit en lettres »]
- Ton : [tutoiement ou vouvoiement] ; style : [trois mots] ; à éviter : [mots]

## 4. Les pages (rempli à l'étape 3)

| Page | Adresse | Objectif | Bouton |
|---|---|---|---|
| Accueil | `/` | [objectif] | [bouton] |

## 5. Règles de contenu

- Rien d'inventé : aucun chiffre, client, témoignage, logo ou photo qui ne vient pas des sources de vérité. Ce qui manque se demande.
- Un chiffre a sa source. Un client cité a donné son accord écrit.
- Le texte se valide avant le style. Une modification de texte passe d'abord dans `contenu/pages.md`.

## 6. Règles de design

- Deux polices au maximum, celles de la section 3. Trois couleurs principales, celles de la section 3.
- Un seul bouton principal, même couleur et même forme partout.
- Corps de texte à 16 px minimum, contraste suffisant.
- Un composant = une section. L'ordre des sections est celui de `contenu/structure.md`.
- Animations sobres, au service du message, jamais deux en même temps, toujours `prefers-reduced-motion`.
- Téléphone d'abord : chaque page se vérifie à 390 px de large, sans défilement horizontal.
- Skills : `frontend-design` pour construire, UI UX Pro Max pour choisir palette et polices, Impeccable pour critiquer et polir avant chaque mise en ligne. Composants : 21st.dev, adaptés à la marque.

## 7. Règles SEO et GEO

- Un H1 unique par page, avec le métier et la cible.
- Un titre d'onglet (60 caractères maximum) et une description (150 caractères environ), différents sur chaque page.
- Une adresse canonique sur chaque page, `lang="fr"`, balises Open Graph.
- Les H2 reprennent des questions réelles de la cible ; la réponse tient dans la première phrase.
- Données structurées JSON-LD (Organization ou ProfessionalService, WebSite, Service, FAQPage, BreadcrumbList) : ce qui est dans le code est écrit sur la page.
- `sitemap.xml`, `robots.txt` et `llms.txt` à jour à chaque nouvelle page.
- Nom, adresse et téléphone écrits exactement pareil partout.
- Images en WebP ou AVIF, avec largeur et hauteur, chargées en différé sauf celle du haut.

## 8. Technique et mise en ligne (rempli à l'étape 6)

- Next.js avec Tailwind, en pages statiques.
- Code : dépôt GitHub privé [nom du dépôt].
- Hébergement : [Cloudflare Pages ou Vercel] ; adresse officielle : [https://...].
- Aucune clé, aucun mot de passe dans le code ni dans le dépôt.

## 9. Avant chaque modification

1. Relis ce fichier et la source de vérité concernée.
2. Fais la modification, puis `npm run build`.
3. Montre le rendu sur ordinateur et sur téléphone.
4. Pour une page nouvelle ou modifiée : vérifie la section 7.
5. Mise en ligne seulement après le « ok » du client.

## 10. Interdits

- Copier le texte, les images ou le code d'un autre site.
- Une image ou un logo inventé.
- Un dépôt public sans demande du client.
- Supprimer un fichier sans accord (il va dans la Corbeille).
