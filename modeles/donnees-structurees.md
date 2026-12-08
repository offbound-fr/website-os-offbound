# Données structurées (JSON-LD), modèles

Un bloc `<script type="application/ld+json">` par type, dans le code de la page. Remplace chaque valeur d'exemple par une valeur réelle. Règle : tout ce qui est dans le bloc est aussi écrit sur la page, mot pour mot. Teste avec le test des résultats enrichis de Google et le validateur de schema.org.

## Entreprise (accueil)

```json
{
  "@context": "https://schema.org",
  "@type": "ProfessionalService",
  "name": "Nom de l'entreprise",
  "url": "https://www.monsite.fr",
  "description": "Ce que tu fais, pour qui, où, en une phrase.",
  "areaServed": "Ville ou région",
  "telephone": "+33 0 00 00 00 00",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Numéro et rue",
    "postalCode": "00000",
    "addressLocality": "Ville",
    "addressCountry": "FR"
  }
}
```

## Offre (une page par offre)

```json
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Nom de l'offre",
  "description": "Pour qui, ce que le client reçoit.",
  "provider": { "@type": "ProfessionalService", "name": "Nom de l'entreprise" },
  "areaServed": "Ville ou région"
}
```

## Questions fréquentes

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "La question, comme le client la pose.",
      "acceptedAnswer": { "@type": "Answer", "text": "La réponse, identique à celle de la page." }
    }
  ]
}
```

## Fil d'Ariane

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Accueil", "item": "https://www.monsite.fr/" },
    { "@type": "ListItem", "position": 2, "name": "Nom de la page", "item": "https://www.monsite.fr/nom-de-la-page" }
  ]
}
```

Les données structurées aident les machines à comprendre la page. Elles ne garantissent aucun affichage particulier dans Google.
