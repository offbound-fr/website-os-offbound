# Étape 6 - La mise en ligne

Le code sur GitHub, le site sur Cloudflare Pages (ou Vercel), l'adresse sur le nom de domaine du client. Avec Cloudflare Pages, tout est gratuit sauf le nom de domaine (une dizaine d'euros par an).

## Tu fais

- Recommande Cloudflare Pages : son plan gratuit héberge un site statique, y compris pour une entreprise. Vercel marche aussi, mais son plan gratuit (Hobby) est réservé à un usage personnel ou non commercial : pour le site d'une entreprise, il faut le plan payant. Dis-le au client avant qu'il choisisse. Vérifie les chemins de menu dans la documentation officielle du service choisi avant de guider le client.
- Avec l'accord du client, crée son dépôt GitHub : **privé**. Le site part dedans. Avant le premier envoi, cherche dans tout le dossier `mon-site` les motifs de clés (`api`, `token`, `secret`, `key=`, `.env`) : rien ne doit sortir. Vérifie que `.env*` est dans `.gitignore`.
- Connecte le dépôt à l'hébergeur : commande de build `npm run build`, dossier publié `out` (export statique). Lance le déploiement. Le site répond sur l'adresse de test de l'hébergeur : ouvre-la et montre-la au client.
- Le nom de domaine :
  - Le client en a déjà un : ajoute-le chez l'hébergeur, puis guide-le pour changer les enregistrements DNS chez son registrar, étape par étape.
  - Il n'en a pas : aide-le à choisir (court, sans tiret, le nom de la marque, de préférence en `.fr` ou `.com`), il l'achète lui-même chez le registrar de son choix. Tu ne saisis jamais ses informations de paiement.
- Choisis une seule adresse officielle : soit `monsite.fr`, soit `www.monsite.fr`. L'autre redirige vers elle. Le site, le sitemap et les adresses canoniques utilisent la même.
- Vérifie que le HTTPS est actif : l'adresse s'ouvre avec le cadenas et `http://` redirige vers `https://`.
- Le DNS peut mettre de quelques minutes à quelques heures : dis-le au client et reviens vérifier.
- Après la mise en ligne : déclare le site sur Google Search Console avec l'adresse officielle, envoie le `sitemap.xml`, demande l'indexation de l'accueil. Le client fait la validation de propriété dans son propre compte Google.
- Explique la suite : chaque modification se fait en parlant à Claude dans le dossier `mon-site` ; il modifie, le client valide, le site se remet en ligne seul à chaque envoi sur GitHub.

## Pour finir

- Complète la partie « 8. Technique et mise en ligne » de `mon-site/CLAUDE.md` et montre-la au client.

## Validée quand

- Le site répond sur l'adresse officielle en HTTPS. Montre l'adresse ouverte.
- L'autre variante (avec ou sans `www`) et `http://` redirigent vers l'adresse officielle.
- `https://adresse/sitemap.xml`, `/robots.txt` et `/llms.txt` s'ouvrent.
- Le dépôt GitHub est privé et ne contient aucune clé.
- Le site est déclaré sur Google Search Console et le sitemap envoyé.
