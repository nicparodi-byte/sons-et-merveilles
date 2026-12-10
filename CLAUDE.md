# Sons & Merveilles — site de l'agence

Site de Sons & Merveilles (sonsetmerveilles.fr). Next.js 16 (App Router, JavaScript, pas TypeScript) + Sanity v4.
Mis à jour le 10 décembre 2026, après la refonte de la page d'accueil.

## Positionnement (à respecter dans tous les textes)
- Sons & Merveilles n'est plus présentée comme une agence « 100 % podcast » : c'est une agence qui répond aux
  enjeux de communication des organisations **par le récit**, quel que soit le format (son, image, rencontre).
- Idée centrale : partir du vécu humain, et penser les publics dès la conception éditoriale.
- Spécialité forte en santé (laboratoires, mutuelles, institutions, associations de patients).
- Le visiteur est vouvoyé et on dit toujours **« vos publics »** (jamais « ses publics »).
- Certains textes anciens parlent encore de « podcast de marque » (FAQ, page Pourquoi un podcast ?) :
  Nicolas est en train de les réécrire. Ne pas les modifier sans qu'il le demande.

## Façon de travailler avec Nicolas
- Il écrit en français : répondre en français, phrases courtes, ton amical.
- Il préfère des questions de clarification plutôt que des suppositions. Vérifier dans les fichiers avant de répondre.
- Toujours vérifier le rendu (ordinateur ~1440 px **et** mobile 375 px) avant de publier, et lui montrer.
- Design : sobre et éditorial. **Pas de pictogrammes / icônes** (« ça fait scolaire »). Lignes fines, typographie forte.
- Textes courts : le visiteur ne doit pas passer trop de temps à lire.
- Ne jamais inventer un chiffre ou un résultat client : le demander à Nicolas ou le reprendre de Sanity / du site.
- Publier = `git push` sur `main` (voir Déploiement). Demander avant de pousser si ce n'est pas explicitement voulu.

## Stack
- Framework : Next.js 16, App Router, JS
- CMS : Sanity v4 — projectId `0p7hme9w`, dataset `production`, Studio sur `/studio`
- Styles : un seul fichier global `app/globals.css` (pas de CSS modules, pas de Tailwind)
- Polices (next/font) : Bebas Neue (titres), Playfair Display (accents en italique), DM Sans (texte), Oswald (logo)
- Formulaire de contact : `app/api/contact/route.js` (Resend)
- Déploiement : Vercel, déploiement automatique à chaque push sur `main`
- Dépôt : `nicparodi-byte/sons-et-merveilles`

## Charte graphique (tokens CSS)
- `--yellow: #F5C518` · `--red: #E8273A` · `--black: #0A0A0A`
- `--white: #F7F4EE` · `--gray: #1A1A1A` · `--mid: #242424`
- Titres de section : `h2.section-title` (Bebas) avec `<em>` en Playfair italique jaune
- Les fonds des sections alternent (noir / gris / jaune / rouge) : garder cette alternance
- Curseur personnalisé : `cursor: none` sur les éléments interactifs
- Animation d'apparition : classe `reveal` → `RevealObserver` ajoute `visible` au défilement
- Respecter `prefers-reduced-motion` pour toute nouvelle animation

## Page d'accueil (`app/page.js`) — ordre actuel
1. **Hero** (`.hero.hero--full`) : photo pleine largeur `public/images/hero-temoin.webp` (interview, témoin à droite),
   dégradé sombre à gauche + vignettage centré sur la témoin. Titre « Faire entendre l'humain ». Photo visible aussi sur mobile.
2. **L'art du récit** (`.manifesto`, fond jaune) : manifeste centré en deux phrases (Playfair, fin de phrase en italique).
3. **Les histoires à l'œuvre** (`components/HomeCases.js`, fond noir) : 3 cartes — Parasport (teaser vidéo),
   Apicil, Pierre Fabre. Sous-titre « Trois projets, trois enjeux de communication. »
   - Images, clients et titres viennent de Sanity (par slug). La phrase d'enjeu, le chiffre clé, l'étiquette
     et la vidéo sont définis dans le tableau `FEATURED` du composant.
   - Effet d'inclinaison au survol : `components/TiltCard.js` (sans `href` = simple bloc, utilisé pour la carte vidéo).
   - Vidéo : `components/TeaserVideo.js` (lecture muette auto à l'écran, bouton son). Fichiers :
     `public/videos/parasport-teaser.mp4` (720p, 6 Mo) et `public/images/parasport-teaser-poster.jpg`.
4. **Un sujet. Plusieurs portes d'entrée.** (`components/PortesSection.js`, fond gris) : schéma en HTML
   (texte indexable) relié par des courbes SVG qui se tracent au défilement. Le titre est le `h2` de la section.
   Formats : Podcasts / Vidéo / Rencontres → Déclinaisons éditoriales / Canaux de diffusion → « Toucher vos publics. »
5. **Pour…** (`.benefits`, fond noir) : « Pour » + 3 bénéfices, trait vertical jaune animé.
6. **Contact** (`.contact`, fond rouge) + footer.
- Le `<head>` de l'accueil contient la balise `business-profile-verification` (via `export const metadata`) : ne pas la retirer.

## Autres pages
| Page | Fichier | Notes |
|------|---------|-------|
| `/realisations` | `app/realisations/page.js` + `components/RealisationsGrid.js` | Grille Sanity, filtres, modale `?modal=slug`. Les cartes sont de vrais liens (SEO). |
| `/realisations/[slug]` | `app/realisations/[slug]/page.js` | Étude de cas si `hasProjectPage` est coché dans Sanity. Sections affichées seulement si le champ est rempli. |
| `/pourquoi-le-podcast` | `app/pourquoi-le-podcast/page.js` | Contient maintenant « 4 formats » (`FormatsSection`) et la FAQ (`FaqSection`), déplacées de l'accueil. |
| `/podcasts-sante` | `app/podcasts-sante/page.js` | Page santé. |
| `/equipe` | `app/equipe/page.js` | Depuis Sanity `teamMember`. |
| `/studio` | `app/studio/[[...tool]]` | Sanity Studio. |
- SEO : `app/sitemap.js` (pages fixes + études de cas Sanity) et `app/robots.js`.
- Footer dupliqué dans chaque page (lien « Podcasts santé » + année automatique).

## Sanity — schémas (`sanity/schemaTypes/`)
- `realisation` : carte, modale, page projet (défi, stratégie, solution, specs, résultats stat1–4, citations, « Et pour votre marque ? »),
  `hasProjectPage`, `featuredStatValue/Label`, `award`, vidéo
- `pourquoiPage` : `featuredProjects` (études de cas de la page Pourquoi)
- `teamMember`, `behindTheScenes`
- Les chiffres affichés sur les pages projet viennent de Sanity, pas du code.

## Vérifier et publier
- Aperçu local : `npm run dev` → http://localhost:3000 (le dashboard Vercel n'est pas nécessaire).
- Lint : `npx eslint app components` — il reste 8 alertes anciennes (non bloquantes) : ne pas en ajouter.
- Publier : `git push` sur `main` → Vercel déploie en 1 à 2 minutes. Vérifier ensuite sur sonsetmerveilles.fr
  (`www` redirige vers le domaine sans `www`).
- Commits : au nom de `nicparodi-byte <nicparodi@gmail.com>`.

## Chantiers en cours / à faire
- Nicolas réécrit la FAQ et décidera où répartir les questions (accueil, Pourquoi un podcast ?, Podcasts santé).
  La question « Êtes-vous une agence généraliste ou spécialisée… » dit encore « 100 % spécialisée en podcast » : à réécrire.
- Études de cas courtes à créer dans Sanity : GSK (Explore), Philips (20 ans de dépistage), Parasport.
  Format voulu : très court (accroche, défi, ce qu'on a fait, specs, résultats, citation).
- Raccourcir sans doute aussi les 3 études de cas existantes avec ce format.
- Le chiffre « 76 % des auditeurs… » (FAQ, page Pourquoi) n'a pas de source nommée dans la FAQ.
- `package-lock.json` n'est plus aligné avec `package.json` (`npm ci` échoue) : à régénérer avec `npm install`.
- CSS inutilisé laissé dans `globals.css` après la refonte (ticker sur l'accueil, `.sectors`, `.process`, `.portes-example`,
  `.about-promise`, `.portes-idea`, `.about--single`) : peut être nettoyé, en vérifiant d'abord qu'aucune page ne l'utilise
  (le ticker sert encore sur /realisations).
- Objectif de fond : être cité par les IA (Google AI Overviews, ChatGPT, Claude) → textes en HTML, phrases claires,
  faits sourcés, données structurées.
