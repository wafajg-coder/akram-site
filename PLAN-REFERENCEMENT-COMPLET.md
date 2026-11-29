# Plan de référencement complet — Metal Pro FR

Document de référence exhaustif, distinct de `SEO-GUIDE.md` (qui reste la version courte/priorisée). Ici : chaque étape détaillée, avec explications, exemples de code, formules de rédaction et critères de validation.

Entreprise : **Metal Pro FR SAS** — 86 Rue Voltaire, 93100 Montreuil — +33 6 83 20 15 41 — contact@metalpro-france.fr — SIREN/TVA FR91101499630.
Pages actuelles : `index.html`, `materiel-btp.html`, `structures-sur-mesure.html`, `clotures-metalliques-escaliers.html`, `equipement-industriel.html`.

---

## Sommaire

1. [SEO technique (on-site)](#1-seo-technique-on-site)
2. [Données structurées (Schema.org / JSON-LD)](#2-données-structurées-schemaorg--json-ld)
3. [Contenu et mots-clés par page](#3-contenu-et-mots-clés-par-page)
4. [SEO local (Google Business Profile & NAP)](#4-seo-local-google-business-profile--nap)
5. [Performance et Core Web Vitals](#5-performance-et-core-web-vitals)
6. [Accessibilité (impact SEO indirect)](#6-accessibilité-impact-seo-indirect)
7. [Maillage interne et architecture du site](#7-maillage-interne-et-architecture-du-site)
8. [Netlinking / backlinks](#8-netlinking--backlinks)
9. [Outils de suivi (Search Console, GA4, Bing)](#9-outils-de-suivi-search-console-ga4-bing)
10. [Autres moteurs et IA génératives](#10-autres-moteurs-et-ia-génératives)
11. [Calendrier de contenu (6 mois)](#11-calendrier-de-contenu-6-mois)
12. [Checklist de suivi mensuel](#12-checklist-de-suivi-mensuel)
13. [KPIs et objectifs réalistes](#13-kpis-et-objectifs-réalistes)

---

## 1. SEO technique (on-site)

### 1.1 Balises `<title>`

Règles :
- 50-60 caractères max (sinon tronqué dans les SERP)
- Format recommandé : `Produit/Service principal | Modificateur local | Marque`
- Un mot-clé différent par page, jamais de doublon

Exemples à vérifier/ajuster :
| Page | Title recommandé |
|---|---|
| `index.html` | `Metal Pro FR — Métallerie & Matériel BTP à Montreuil (93)` |
| `materiel-btp.html` | `Négoce Matériel BTP : Échafaudages, Étais | Metal Pro FR` |
| `structures-sur-mesure.html` | `Fabrication Structures Métalliques Sur Mesure | Metal Pro FR` |
| `clotures-metalliques-escaliers.html` | `Clôtures Métalliques & Escaliers Acier Sur Mesure | Metal Pro FR` |
| `equipement-industriel.html` | `Équipement Industriel Sur Mesure : Convoyeurs, Châssis | Metal Pro FR` |

### 1.2 Meta description

- 140-160 caractères, incite au clic (verbe d'action, bénéfice, zone géo)
- Formule : `[Ce qu'on fait] + [pour qui/où] + [CTA]`
- Exemple : `Fabrication et pose de clôtures métalliques, portails et escaliers sur mesure en Île-de-France. Devis gratuit sous 48h. Metal Pro FR, Montreuil.`

### 1.3 Balise canonical

```html
<link rel="canonical" href="https://metalpro-france.fr/nom-de-la-page.html">
```
Déjà présent partout (vérifié). Point de vigilance : s'assurer que l'URL canonique utilise toujours `https://` et le domaine final (pas de `www.` si le site n'en a pas, et inversement — rester cohérent).

### 1.4 Open Graph / Twitter Card

Balises minimales par page :
```html
<meta property="og:type" content="website">
<meta property="og:title" content="(même texte ou variante du <title>)">
<meta property="og:description" content="(même texte que meta description)">
<meta property="og:url" content="https://metalpro-france.fr/nom-page.html">
<meta property="og:image" content="https://metalpro-france.fr/images/og-image.jpg">
<meta property="og:locale" content="fr_FR">
<meta name="twitter:card" content="summary_large_image">
```
À vérifier : les pages légales (`mentions-legales.html`, `cgv.html`, `confidentialite.html`) n'ont pas d'OG — c'est normal, elles ne sont pas faites pour être partagées, mais ajouter `<meta name="robots" content="noindex, follow">` dessus est une bonne pratique (évite le contenu dupliqué/faible valeur dans l'index Google).

### 1.5 Hiérarchie des titres (H1-H6)

- 1 seul `<h1>` par page (✅ déjà respecté)
- Les `<h2>` doivent reprendre des variantes de mots-clés secondaires, pas juste "Nos services" / "Contact" (trop génériques pour le SEO)
- Exemple sur `clotures-metalliques-escaliers.html` : remplacer un `<h2>Nos produits</h2>` générique par `<h2>Clôtures métalliques industrielles sur mesure</h2>`, `<h2>Escaliers acier et garde-corps</h2>`

### 1.6 URLs

- Déjà propres (`materiel-btp.html`, sans paramètres, sans majuscules, avec tirets) ✅
- Si découpage futur des catalogues (voir section 3.4), garder la même convention : `garde-corps.html`, `portails-industriels.html`, etc.

### 1.7 `robots.txt`

Contenu actuel :
```
User-agent: *
Allow: /

Sitemap: https://metalpro-france.fr/sitemap.xml
```
Suffisant pour un site de cette taille. Si des pages utilitaires sont créées plus tard (ex. page de remerciement après formulaire), les exclure :
```
Disallow: /merci.html
```

### 1.8 `sitemap.xml`

- Mettre à jour `<lastmod>` à chaque modification réelle de contenu (pas de façon automatique/fausse — Google pénalise les `lastmod` non fiables)
- Ajouter chaque nouvelle page créée (ex. future page "Réalisations")
- Garder `priority` cohérent : 1.0 pour l'accueil, 0.8 pour les catalogues, 0.3-0.5 pour les pages légales (si on choisit de les inclure)

### 1.9 Gestion des erreurs (404)

- `404.html` existe déjà ✅ — vérifier qu'il renvoie bien un code HTTP **404** (pas 200) : dépend de la config serveur/hébergeur, pas du fichier lui-même. À tester avec :
```bash
curl -I https://metalpro-france.fr/page-inexistante
```
doit renvoyer `HTTP/1.1 404 Not Found`.

### 1.10 HTTPS et sécurité

- Vérifier le certificat SSL valide (cadenas navigateur)
- Forcer la redirection HTTP → HTTPS côté hébergeur
- Forcer `www` → non-`www` (ou l'inverse) de façon cohérente avec le `canonical` choisi, pour éviter le contenu dupliqué

---

## 2. Données structurées (Schema.org / JSON-LD)

### 2.1 Enrichir le `LocalBusiness` existant (index.html)

Bloc actuel minimal. Version enrichie recommandée :
```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Metal Pro FR",
  "legalName": "Metal Pro FR SAS",
  "url": "https://metalpro-france.fr/",
  "telephone": "+33683201541",
  "email": "contact@metalpro-france.fr",
  "image": "https://metalpro-france.fr/images/logo-metalpro.jpg",
  "priceRange": "€€",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "86 Rue Voltaire",
    "postalCode": "93100",
    "addressLocality": "Montreuil",
    "addressRegion": "Île-de-France",
    "addressCountry": "FR"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 48.8638,
    "longitude": 2.4432
  },
  "areaServed": ["Montreuil", "Paris", "Île-de-France"],
  "vatID": "FR91101499630",
  "taxID": "101499630",
  "openingHoursSpecification": {
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"],
    "opens": "08:00",
    "closes": "18:00"
  },
  "sameAs": [
    "https://www.google.com/maps/place/LIEN_FICHE_GOOGLE_BUSINESS",
    "https://www.linkedin.com/company/metal-pro-fr"
  ]
}
```
Note : coordonnées GPS ci-dessus approximatives pour "86 Rue Voltaire, Montreuil" — à remplacer par les coordonnées exactes récupérées via Google Maps (clic droit sur le point → "Plus d'infos sur cet endroit" affiche lat/long précis).

### 2.2 Bloc `Service` par page catalogue

Exemple pour `structures-sur-mesure.html` :
```json
{
  "@context": "https://schema.org",
  "@type": "Service",
  "serviceType": "Fabrication de structures métalliques sur mesure",
  "provider": {
    "@type": "LocalBusiness",
    "name": "Metal Pro FR"
  },
  "areaServed": "Île-de-France",
  "description": "Conception, chaudronnerie et pose de structures métalliques sur mesure : charpentes, passerelles, mezzanines industrielles."
}
```
Adapter `serviceType` et `description` pour chaque page (`materiel-btp.html` → `"Négoce de matériel BTP"`, etc.)

### 2.3 Bloc `FAQPage` (gain direct en rich snippets)

À ajouter en bas de chaque page catalogue, après avoir rédigé les 3-5 Q/R visibles dans le HTML (jamais de contenu caché uniquement en JSON-LD — Google l'exige visible à l'utilisateur) :
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Quel est le délai de fabrication d'une structure métallique sur mesure ?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Le délai moyen est de 3 à 6 semaines selon la complexité du projet et le volume de la commande, de l'étude technique à la livraison."
      }
    },
    {
      "@type": "Question",
      "name": "Livrez-vous en dehors de l'Île-de-France ?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Oui, nous livrons sur toute la France métropolitaine. Un devis de transport est établi selon la distance et le volume."
      }
    }
  ]
}
```

### 2.4 Bloc `BreadcrumbList` (fil d'Ariane)

Utile si un menu de navigation hiérarchique est ajouté (ex. Accueil > Catalogue > Structures sur mesure) :
```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type": "ListItem", "position": 1, "name": "Accueil", "item": "https://metalpro-france.fr/"},
    {"@type": "ListItem", "position": 2, "name": "Structures sur mesure", "item": "https://metalpro-france.fr/structures-sur-mesure.html"}
  ]
}
```

### 2.5 Validation

Après chaque ajout/modif, tester avec :
- https://search.google.com/test/rich-results (officiel Google)
- https://validator.schema.org/ (validation stricte du schéma)

---

## 3. Contenu et mots-clés par page

### 3.1 Méthode de recherche de mots-clés

1. **Google lui-même** : taper le mot-clé principal, regarder "Autres questions posées" et "Recherches associées" en bas de page
2. **Google Search Console** (après 4-6 semaines de données) : rapport Performances → filtrer par page → voir les requêtes qui génèrent des impressions mais peu de clics → ce sont des mots-clés pour lesquels Google sait que la page est pertinente mais où le contenu/titre ne convainc pas assez
3. **AnswerThePublic / Also Asked** (gratuit en version limitée) : génère les questions réelles tapées autour d'un mot-clé
4. **Suggestions de recherche Google** : commencer à taper "clôture métallique" et noter les complétions automatiques

### 3.2 Table de mots-clés cibles détaillée

| Page | Mot-clé principal | Mots-clés secondaires | Intention de recherche |
|---|---|---|---|
| `index.html` | métallerie Montreuil | négoce matériel BTP Île-de-France, fabricant structures métalliques 93 | Navigationnelle / marque + locale |
| `materiel-btp.html` | échafaudage modulaire France | étais réglables prix, location matériel BTP, négoce matériel chantier | Transactionnelle |
| `structures-sur-mesure.html` | fabrication structure métallique sur mesure | chaudronnerie sur plan, passerelle industrielle acier, mezzanine métallique | Transactionnelle / informationnelle |
| `clotures-metalliques-escaliers.html` | clôture métallique industrielle | escalier acier sur mesure, portail site industriel, garde-corps métallique | Transactionnelle |
| `equipement-industriel.html` | convoyeur à rouleaux sur mesure | châssis métallique atelier, chariot de manutention industriel | Transactionnelle |

### 3.3 Structure de contenu recommandée par page catalogue

Chaque page catalogue doit contenir, dans cet ordre :
1. `<h1>` avec le mot-clé principal
2. Un paragraphe d'intro de 50-80 mots qui répond immédiatement à "qu'est-ce que c'est / pour qui"
3. Sections par sous-produit/service avec `<h2>` dédiés
4. **Un bloc de texte de 150-300 mots** (actuellement probablement trop visuel/liste selon le `SEO-GUIDE.md`) répondant aux questions concrètes d'un acheteur B2B :
   - Délais de fabrication/livraison
   - Zones desservies
   - Normes respectées (ex. NF, Eurocode pour structures métalliques, DTU pour le BTP)
   - Types de finitions (galvanisation, thermolaquage, peinture époxy...)
   - Processus de devis (délai de réponse, visite technique éventuelle)
5. Une FAQ de 3-5 questions (voir section 2.3)
6. Un CTA final clair vers le formulaire de contact

### 3.4 Découpage futur des catalogues (moyen terme)

Les 4 pages actuelles sont des catalogues généralistes. Pour capter plus de requêtes de longue traîne, envisager de scinder :

- `clotures-metalliques-escaliers.html` → `garde-corps-metallique.html`, `portails-industriels.html`, `escaliers-metalliques-sur-mesure.html`
- `equipement-industriel.html` → `convoyeurs-industriels.html`, `chassis-metalliques.html`

Avantage : chaque page cible un mot-clé précis avec son propre `<h1>`, sa propre meta description, ses propres photos → plus de "portes d'entrée" depuis la recherche organique. Inconvénient : plus de pages à maintenir, nécessite un vrai contenu différenciant par page (pas du duplicate content).

### 3.5 Page géographique / locale

Ajouter une section (sur l'accueil ou une page dédiée `zone-intervention.html`) listant les villes/départements desservis, avec le nom des villes répété naturellement dans le texte (pas du keyword stuffing — des phrases normales mentionnant "Paris, Montreuil, Saint-Denis, Bobigny et l'ensemble de la Seine-Saint-Denis").

### 3.6 Page "Réalisations" / "Nos chantiers"

Priorité haute selon le guide existant. Contenu recommandé par réalisation :
- Photo avant/après ou photo finale
- Type de client (particulier/entreprise/collectivité — anonymisé si besoin)
- Description courte du besoin et de la solution apportée
- Localisation (ville) — bon pour le SEO local
- Lien vers la page catalogue correspondante (maillage interne)

Cette page apporte du contenu frais régulièrement indexable, ce qu'un site vitrine statique n'a pas naturellement.

---

## 4. SEO local (Google Business Profile & NAP)

### 4.1 Cohérence NAP (Name, Address, Phone)

Le nom, l'adresse et le téléphone doivent être **identiques au caractère près** partout :
- Site web (footer, mentions légales, JSON-LD)
- Fiche Google Business Profile
- Annuaires (Pages Jaunes, Kompass...)

Référence unique à utiliser partout :
```
Metal Pro FR
86 Rue Voltaire, 93100 Montreuil
+33 6 83 20 15 41
```
Vérifier qu'aucune variante ("Rue Voltaire" vs "rue Voltaire", "06 83 20 15 41" vs "+33 6 83 20 15 41") ne traîne sur une des pages du site ou une fiche existante.

### 4.2 Création/optimisation de la fiche Google Business Profile

1. https://business.google.com → créer ou revendiquer la fiche
2. Catégorie principale : "Fabricant de structures métalliques" ou "Fournisseur de matériel de construction" (tester laquelle remonte le mieux pour les requêtes cibles — modifiable après coup)
3. Catégories secondaires : "Métallier", "Soudeur", "Fournisseur de matériel industriel"
4. Description (750 caractères max) : reprendre les mots-clés principaux de façon naturelle, mentionner la zone géographique
5. Attributs : "Devis gratuit", accessibilité, etc. si applicable
6. 10-15 photos réelles (atelier, réalisations, équipe, produits) — réutiliser `/photos` et `/images`
7. Horaires identiques au JSON-LD du site (lun-ven 8h-18h)
8. Activer Messages + Q&A
9. Publier une "post" tous les 15 jours environ (nouveauté, réalisation, offre) — Google favorise les fiches actives

### 4.3 Stratégie d'avis clients

- Demander l'avis **juste après la livraison/fin de chantier**, quand la satisfaction est fraîche
- Lien direct court (`g.page/r/...`) généré depuis la fiche, à envoyer par SMS/email
- Répondre à **tous** les avis, positifs et négatifs, sous 48h
- Objectif réaliste : 1-2 avis/mois en continu plutôt qu'une campagne ponctuelle (Google valorise la régularité)

### 4.4 Annuaires locaux et sectoriels

| Annuaire | Intérêt | Gratuit |
|---|---|---|
| Pages Jaunes | Autorité forte en France, très indexé | Oui (version de base) |
| Kompass | Pertinent B2B | Oui (version de base) |
| CCI locale (Seine-Saint-Denis) | Lien local de qualité | Souvent oui pour les adhérents |
| Batiweb / Batiproduits | Sectoriel BTP, bon ciblage | Variable |
| Societe.com / Verif.com | Autorité (données légales), déjà probablement indexé automatiquement | Oui |

---

## 5. Performance et Core Web Vitals

(Repris du `README.md` — audit déjà fait, à ne pas dupliquer entièrement ici, mais rappel du lien avec le SEO : Google utilise les **Core Web Vitals** comme facteur de classement direct.)

Métriques à surveiller dans Search Console (rapport "Expérience sur la page") :
- **LCP** (Largest Contentful Paint) : < 2,5s — impacté fortement par les images lourdes identifiées dans le README
- **INP** (Interaction to Next Paint, remplace FID) : < 200ms
- **CLS** (Cumulative Layout Shift) : < 0,1 — vérifier que les images ont des dimensions `width`/`height` explicites pour éviter les sauts de mise en page

Actions SEO-pertinentes (au-delà du README) :
- Compresser/convertir les images lourdes en `.webp` (déjà fait selon le dernier commit ✅, mais vérifier les images en base64 mentionnées dans le README — à migrer en fichiers externes avec cache navigateur)
- `loading="lazy"` sur toutes les images hors du premier écran (✅ déjà fait globalement)
- `<link rel="preconnect" href="https://fonts.googleapis.com">` et `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` pour accélérer le chargement des polices

---

## 6. Accessibilité (impact SEO indirect)

Google ne classe pas directement sur l'accessibilité, mais les deux se recoupent fortement :
- `alt` descriptifs sur les images (déjà fait ✅) — veiller à ce qu'ils décrivent le contenu réel (ex. `alt="Escalier métallique extérieur avec garde-corps, installé à Montreuil"` plutôt que `alt="image1"`)
- Contraste texte/fond suffisant (palette noir/or mentionnée dans le README — vérifier le ratio WCAG AA minimum 4.5:1)
- Hiérarchie de titres logique (profite à la fois aux lecteurs d'écran et à la compréhension du contenu par Google)
- Liens avec un texte explicite (éviter "cliquez ici" — préférer "voir nos structures sur mesure")

---

## 7. Maillage interne et architecture du site

1. Chaque page catalogue doit avoir, dans le corps du texte (pas que dans le menu), un lien contextuel vers au moins une autre page catalogue pertinente (ex. sur `structures-sur-mesure.html`, un lien vers `equipement-industriel.html` si le texte mentionne des châssis)
2. Le footer doit répéter les liens vers toutes les pages principales (catalogue + légales) — déjà probablement le cas, à vérifier
3. Évitez les liens "orphelins" : toute nouvelle page créée doit être linkée depuis au moins 2 pages existantes + ajoutée au sitemap
4. Fil d'Ariane visible (voir `BreadcrumbList` section 2.4) si l'arborescence se complexifie

---

## 8. Netlinking / backlinks

### 8.1 Principe

Un backlink de qualité = un lien depuis un site pertinent, réel et à forte autorité. Mieux vaut 5 liens pertinents que 100 liens d'annuaires génériques.

### 8.2 Sources prioritaires

1. **Annuaires professionnels sectoriels** (voir table section 4.4)
2. **Fédérations/syndicats professionnels** (métallerie, BTP) — si Metal Pro FR est adhérent, demander un lien depuis leur annuaire de membres (lien à forte pertinence thématique)
3. **Partenaires et fournisseurs** — proposer un lien croisé ("nos partenaires") si une relation commerciale existe déjà
4. **Clients avec un site web** (B2B) — après un chantier réussi, proposer une mention croisée ("réalisé par Metal Pro FR")
5. **Presse locale / économique** (ex. Le Parisien édition 93, journaux économiques locaux) — opportunité si événement notable (nouvelle implantation, recrutement, chantier remarquable)

### 8.3 À éviter absolument

- Achat de liens (risque de pénalité manuelle Google)
- Annuaires génériques de faible qualité (spam de masse)
- Échanges de liens artificiels en grand nombre
- Réseaux de "PBN" (private blog networks)

---

## 9. Outils de suivi (Search Console, GA4, Bing)

### 9.1 Google Search Console

- Propriété à ajouter : `metalpro-france.fr` (type Domaine si accès DNS, sinon Préfixe d'URL)
- Soumettre `sitemap.xml`
- Utiliser "Inspection d'URL" pour demander l'indexation de chaque nouvelle page
- Rapports à consulter régulièrement : Performances, Couverture, Expérience sur la page, Liens (backlinks détectés)

### 9.2 Google Analytics 4

- Déjà installé sur toutes les pages (`G-G5BXSX4BJE`) ✅
- À faire : relier GA4 ↔ Search Console (Admin GA4 → Liens de produits)
- Configurer des **événements de conversion** : clic sur `tel:`, clic sur `mailto:`, soumission du formulaire de contact — essentiel pour savoir quelles pages/mots-clés génèrent de vraies demandes de devis, pas juste du trafic

### 9.3 Bing Webmaster Tools

- Import en un clic depuis Search Console (https://www.bing.com/webmasters)
- Alimente aussi Yahoo, DuckDuckGo, Ecosia et Copilot

---

## 10. Autres moteurs et IA génératives

Rien de spécifique à soumettre pour Qwant, ChatGPT Search, Perplexity ou les AI Overviews de Google : ces outils s'appuient sur les index existants (Google/Bing) et favorisent le contenu qui répond clairement à une question précise. Tout le travail des sections 2 (FAQPage), 3 (contenu détaillé) et 4 (signaux de confiance locaux) profite automatiquement à ces canaux, sans action supplémentaire.

---

## 11. Calendrier de contenu (6 mois)

| Mois | Action principale |
|---|---|
| Mois 1 | Search Console + GA4 relié + fiche Google Business créée et complétée |
| Mois 2 | Enrichissement texte + FAQ sur les 4 pages catalogue (section 3.3) |
| Mois 3 | Création de la page "Réalisations" (3-5 chantiers au lancement) + JSON-LD Service/FAQPage sur toutes les pages |
| Mois 4 | Premiers backlinks (annuaires + fédération professionnelle) + 5 avis Google demandés |
| Mois 5 | Analyse des requêtes Search Console (4-6 semaines de données) → ajustement des titles/contenus sous-performants |
| Mois 6 | Décision sur le découpage des catalogues (section 3.4) selon les données de trafic accumulées |

---

## 12. Checklist de suivi mensuel

- [ ] Search Console → Couverture : 0 erreur d'indexation
- [ ] Search Console → Expérience sur la page : pas de régression Core Web Vitals
- [ ] Search Console → Performances : nouvelles requêtes apparues → noter pour enrichir le contenu
- [ ] Google Business Profile → tous les avis récents ont une réponse
- [ ] Google Business Profile → au moins 1 nouvelle photo ou post dans le mois
- [ ] Vérifier qu'aucun lien interne n'est cassé (404)
- [ ] GA4 → vérifier que les conversions (tel/mail/formulaire) sont bien trackées

---

## 13. KPIs et objectifs réalistes

Le SEO local B2B est lent : compter **3 à 6 mois** avant des résultats organiques significatifs, et jusqu'à 12 mois pour un positionnement stable sur des requêtes concurrentielles.

| Indicateur | Où le mesurer | Objectif 6 mois |
|---|---|---|
| Impressions totales | Search Console | Croissance continue mois après mois |
| Position moyenne sur mots-clés cibles | Search Console | Top 10 sur au moins 3 des 5 mots-clés principaux |
| Clics organiques | Search Console / GA4 | Croissance mesurable, même modeste |
| Demandes de devis issues du SEO | GA4 (conversions) | Au moins 1-2 demandes qualifiées/mois attribuables au trafic organique |
| Avis Google | Google Business Profile | 10+ avis avec note ≥ 4,5 |
| Pack local ("3 résultats + carte") | Recherche manuelle "métallerie Montreuil" | Apparition dans le pack local |

---

*Document complémentaire à `SEO-GUIDE.md` (version courte/priorisée). Mettre à jour cette checklist au fur et à mesure que les actions sont réalisées.*
