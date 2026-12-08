# Étape 5 - Les bases SEO et GEO

SEO : être trouvé sur Google. GEO : être cité dans les réponses de ChatGPT, Claude, Perplexity. Les deux reposent sur la même chose : un site clair, rapide, où chaque page répond à une question précise. On fait le 80/20, pas plus.

## Tu fais

### Chaque page
- Un seul titre principal (H1) par page, avec le métier et la cible. Les titres suivants (H2, H3) suivent l'ordre logique, ils ne servent pas à grossir le texte.
- Un titre d'onglet de 60 caractères maximum et une description d'environ 150 caractères, différents sur chaque page, repris de `pages.md`.
- Une adresse courte, sans accents, qui dit la page. Une adresse canonique (`rel="canonical"`) sur chaque page.
- `lang="fr"` sur la page. Si le site a une deuxième langue : une adresse par langue et les balises `hreflang`.
- Les balises Open Graph (titre, description) pour les aperçus quand on partage le lien.
- Une page par offre, une page par cas client. Les pages se renvoient des liens entre elles (de l'accueil vers chaque offre, de chaque offre vers ses cas).

### Le contenu qui répond aux questions
- Les titres H2 reprennent des questions réelles (« Combien coûte un audit énergétique ? »), la réponse tient dans la première ou les deux premières phrases, le détail suit. C'est ce que Google met en avant et ce que les IA reprennent.
- La FAQ de l'accueil, et 3 questions propres à chaque page d'offre.
- Des chiffres précis et sourcés (112, pas « plus de 100 »), des cas clients chiffrés avec le contexte.
- Le nom, l'adresse et le téléphone écrits exactement pareil partout : site, pied de page, données structurées, fiche Google. Les moteurs et les IA recoupent.
- Une page À propos avec qui tu es, ton parcours, ce que tu as fait : c'est ce qui permet de te présenter comme une entité réelle et fiable.
- La date de dernière mise à jour sur les pages qui parlent de prix, de délais ou de règles.

### Les données structurées (JSON-LD)
- Dans le code de chaque page, un bloc `application/ld+json` : `Organization` ou `ProfessionalService` (nom, adresse, zone, coordonnées), `WebSite`, `Service` pour chaque offre, `FAQPage` pour la FAQ, `BreadcrumbList` pour le fil d'Ariane.
- Règle : ce qui est dans le code est aussi écrit sur la page, mot pour mot. Jamais une donnée cachée qui n'est pas visible.
- Les modèles sont dans `modeles/donnees-structurees.md`. Teste chaque page avec le test des résultats enrichis de Google et le validateur de schema.org.
- Ne promets pas au client un affichage particulier dans Google : les données structurées aident les machines à comprendre la page, Google décide de ce qu'il affiche.

### Les fichiers pour les robots
- `sitemap.xml` : la liste de toutes les pages publiques, générée par le site.
- `robots.txt` : autorise l'exploration du site, bloque ce qui ne doit pas être indexé. Pour les robots d'IA, demande au client : autoriser les robots de recherche des IA (pour être cité) et choisir s'il autorise ou non ceux qui servent à entraîner les modèles. Vérifie dans la documentation officielle de chaque éditeur le nom actuel de chaque robot avant d'écrire la liste. Modèle : `modeles/robots.txt`.
- `llms.txt` à la racine : un fichier texte qui résume le site pour les IA (qui tu es, ce que tu fais, les pages importantes avec une ligne chacune). Aucun moteur ne promet de le lire, il coûte dix minutes. Modèle : `modeles/llms.txt`.

### La vitesse et le téléphone
- Objectifs de vitesse (Core Web Vitals) : affichage du contenu principal en moins de 2,5 secondes, pas de saut de mise en page (moins de 0,1), réaction au toucher en moins de 200 millisecondes.
- Images au format WebP ou AVIF, avec leur largeur et leur hauteur écrites, chargées en différé sauf celle du haut de page.
- Deux polices au maximum, peu de JavaScript, pas de script tiers inutile.
- Test sur téléphone : la page se lit sans zoom, les boutons se touchent facilement.

### Les outils de suivi (deux, pas plus)
- Google Search Console : déclare le site, envoie le `sitemap.xml`, demande l'indexation de l'accueil. À faire après la mise en ligne (étape 6).
- Fiche d'établissement Google si le client a une adresse ou une zone locale : mêmes nom, adresse, téléphone que le site.
- Bing Webmaster Tools est gratuit et rapide à brancher : optionnel.

### Mesurer le GEO
- Note 10 questions que se pose la cible. Une fois par mois, pose-les à ChatGPT, Claude et Perplexity. Note si le site ou le nom du client est cité, et laquelle de ses pages. Garde le tableau dans `mon-site/contenu/geo-suivi.md`.

## Validée quand

- Chaque page a un H1 unique, un titre d'onglet, une description, une adresse canonique : liste le tout dans un tableau et montre-le.
- `sitemap.xml`, `robots.txt` et `llms.txt` s'ouvrent en local à la racine du site.
- Les données structurées de l'accueil et d'une page d'offre passent le validateur sans erreur.
- Le client a décidé et noté quels robots d'IA il autorise.
- La page d'accueil passe un test de vitesse sur téléphone sans point rouge sur les trois indicateurs.
