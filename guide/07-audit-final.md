# Étape 7 - L'audit final, SEO et sécurité

Fichier produit : `mon-site/contenu/audit.md`

## Tu fais

Lance l'audit sur le site en ligne, pas en local. Pour chaque ligne : résultat, preuve, correction si besoin. Corrige les problèmes avec l'accord du client, remets en ligne, vérifie à nouveau.

### SEO et GEO
- Chaque page : un H1, un titre d'onglet (60 caractères maximum), une description, une adresse canonique. Aucune page sans titre ou avec le même titre qu'une autre.
- `sitemap.xml` : toutes les pages publiques y sont, aucune page en erreur.
- `robots.txt` : il autorise le site, et correspond au choix du client sur les robots d'IA.
- `llms.txt` : il existe, les liens fonctionnent.
- Données structurées : valides sur l'accueil, une page d'offre, un cas client, la FAQ.
- Liens : aucun lien cassé, aucune page orpheline (chaque page reçoit un lien d'une autre).
- Images : toutes ont un texte alternatif et des dimensions.
- Vitesse et téléphone : les trois indicateurs au vert sur l'accueil et une page d'offre, version téléphone.
- Cohérence : nom, adresse et téléphone identiques partout.
- Les 10 questions de la cible posées à ChatGPT, Claude et Perplexity : résultat noté dans `geo-suivi.md` comme point de départ.

### Sécurité
- Aucune clé, aucun mot de passe, aucun jeton dans le code ni dans l'historique du dépôt GitHub (cherche dans l'historique, pas seulement dans les fichiers actuels). S'il y en a un : le client le révoque chez le service concerné et en crée un nouveau.
- Le dépôt GitHub est privé. Le compte GitHub et le compte de l'hébergeur ont l'authentification à deux facteurs.
- HTTPS actif partout, `http://` redirige.
- Les dépendances à jour : `npm audit`, corrige ce qui est grave.
- Les formulaires : protection contre le spam (un champ piège caché ou une vérification gratuite de type Cloudflare Turnstile) ; les messages arrivent dans la boîte du client, pas dans le code.
- Aucun script tiers dont le client ne connaît pas l'usage.

### Légal
- Mentions légales (éditeur, forme juridique, SIREN, adresse, directeur de la publication, hébergeur) : modèle dans `modeles/mentions-legales.md`, remplis avec les informations réelles du client.
- Politique de confidentialité : quelles données sont collectées, pourquoi, combien de temps, comment demander leur suppression.
- Pas de cookie de suivi publicitaire. Si le client veut des statistiques, propose un outil sans cookie. Un bandeau de cookies n'est nécessaire que s'il y a des cookies non essentiels.
- Pas de témoignage, de logo ou de photo sans l'accord écrit de la personne ou du client.

## Validée quand

- `audit.md` liste chaque ligne ci-dessus avec son résultat et sa preuve.
- Aucune ligne de sécurité en échec. Les lignes SEO en échec sont corrigées ou notées avec la raison et la date de correction.
- Le client a lu `audit.md` et sait comment demander une modification à Claude.
- Rappelle-lui la routine : une fois par mois, les 10 questions aux IA ; à chaque nouveau cas client, une nouvelle page.
