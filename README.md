# Le Comptoir Du Cheveu

Site vitrine du salon de coiffure **Le Comptoir Du Cheveu** (5 rue de Siam, 29200 Brest).
Site statique : HTML, CSS et JavaScript, sans étape de build ni dépendance externe au chargement (librairies, polices et images sont dans le dépôt).

## Lancer le site

N'importe quel serveur statique convient :

```bash
python3 -m http.server 8000
```

Puis ouvrir <http://localhost:8000>. (Passer par un serveur, pas par `file://`, pour que les polices se chargent.)

## Déploiement (GitHub Pages)

Le site est publié par le workflow `.github/workflows/pages.yml` à chaque fusion dans `main` (ou à la main depuis l'onglet Actions : « Run workflow »). Seuls `index.html` et `assets/` sont envoyés.

Adresse attendue : <https://loopifyagency.github.io/site-le-comptoir-du-cheveu/>

Réglage à faire une seule fois : **Settings > Pages > Build and deployment > Source = GitHub Actions**. Tous les chemins du site sont relatifs, il fonctionne aussi bien sous ce sous-dossier que sur un nom de domaine à la racine.

## Direction artistique

**Un bistrot en plein jour.** Lumineux, rustique, un peu vintage : papier crème, kraft et sauge pâle (les murs verts du salon), encre brune, bois de pin et lumière d'ampoules à filament. Les ardoises noires restent accrochées au mur pour les tarifs et les avis, en contrepoint.

- **Fil rouge : le pointillé.** Points de conduite des menus (nom ········ prix), ligne de coupe du préchargeur, perforations, bords de boutons, soulignement des liens, focus clavier, barres de progression.
- **Palette** : `crème` #f7f0de (fond de page), `kraft` #e7d5ae, `sauge` #dce2c6, `encre` #1f1a14 (texte), `encre douce` #66594a (texte secondaire), `laiton` #8f5f1f (notes manuscrites, intertitres), `papier` #fbf6e9 (tirages, ticket) ; côté ardoises : `ardoise` #14110e, `cendre` #aaa296 et `craie` #f4eddc. Contrastes vérifiés (texte courant ≥ 4,9:1).
- **Images en couleur**, telles que photographiées. L'ambiance vintage vient du papier (fibres, rousseurs légères, vignettage), du grain, des tirages cadrés et scotchés, des ombres chaudes, et non d'un filtre sur les photos.
- **Typographies** (auto-hébergées) : Holtwood One SC (caractères de bois d'affiche, titres géants), Libre Franklin (texte), Covered By Your Grace (notes manuscrites), Special Elite (ticket de caisse).
- **Séparateurs** : bords en dents de scie (ciseaux cranteurs) entre toutes les sections, tickets découpés, bandes de scotch kraft.

## Sections et mouvements

| Section | Mise en scène |
|---|---|
| Préchargeur | Des ciseaux coupent un pointillé de gauche à droite avec un compteur, puis l'écran s'ouvre en deux. |
| Hero | Titre lettre par lettre derrière un masque, parallax sur 4 couches (fond, mot fantôme, tirages photo, lampes), lampes suspendues qui se balancent et scintillent, **lampe de comptoir** : la lumière suit le curseur et révèle des notes manuscrites cachées. |
| Marquee | Deux bandes qui se croisent ; vitesse et sens réagissent au scroll. |
| Savoir-faire | Section **pinnée** en 4 temps, rideau d'images, Ken Burns, rail pointillé qui se remplit. |
| La carte | **Défilement horizontal** piloté par le scroll : une ardoise par famille de prestations, inclinaison 3D avec reflet. |
| Le ticket | Un ticket de caisse qui s'imprime, chiffres qui comptent. |
| Galerie | Deux grilles : les photos de cheveux en portrait, puis le salon en paysage (haute définition). Révélation en cercle, colonnes décalées, image qui bouge dans son cadre, inclinaison 3D et légende au survol. |
| Avis | Carrousel glissable (souris, tactile, flèches du clavier), boutons précédent/suivant, pause. |
| Bon à savoir | Accordéon animé. |
| Rendez-vous | Numéro cliquable géant et sceau tournant magnétique. |
| Nous trouver | Carte Google Maps, horaires avec le jour courant surligné, statut « ouvert / fermé » calculé à l'heure de Brest. |
| Pied de page | Nom géant révélé lettre par lettre. |

Aussi : en-tête qui se cache au scroll descendant, menu mobile plein écran, barre de progression de lecture, boutons magnétiques, curseur (écrans à pointeur précis uniquement), bouton « Appeler » flottant sur mobile.

## Accessibilité et robustesse

- `prefers-reduced-motion` : préchargeur réduit à un fondu, pas de défilement fluide ni d'épinglage, mises en page empilées, aucune animation d'entrée.
- Fonctionne **sans JavaScript** (contenu empilé, tout reste lisible et cliquable).
- Mobile et tablette : sections épinglées désactivées, la carte passe en pile verticale.
- Navigation clavier complète (focus en pointillé), lien d'évitement, titres hiérarchisés, textes alternatifs, carrousel avec pause (WCAG 2.2.2) et annonce de position, accordéon et menu avec `aria-expanded`.
- SEO : `title`, meta description, données structurées `HairSalon` (adresse, téléphone, horaires).

## Contenu

- **Repris du brief tel quel** : forfaits, durées, prix, mises en garde, horaires, numéro de téléphone, lien Planity, lien Google Maps, et les 5 avis (mot pour mot, y compris les fautes de frappe et les emojis).
- **Rédigé pour le site** : accroches, titres, textes de la section « savoir-faire », FAQ. Ils ne reprennent que des faits du brief ; rien n'a été inventé (pas de note, pas d'ancienneté, pas de nombre de clients).
- **Chiffres du ticket** (calculés sur les données) : 20 prestations à la carte, 5 jours d'ouverture, 9 h d'affilée du mardi au vendredi, forfait le plus doux dès 28 €.
- Les deux liens « réseaux sociaux » du brief étaient la même adresse Planity : un seul lien est affiché.

### Modifier les horaires

Les horaires apparaissent à quatre endroits : le tableau de la section « Nous trouver » et le pied de page (`index.html`), les données structurées (`index.html`, bloc JSON-LD) et l'objet `HOURS` en haut de `assets/js/main.js` (statut ouvert/fermé). La note « Mercredi 11 novembre (Armistice) » s'affiche automatiquement jusqu'au 11/11/2026 puis disparaît (voir `data-armistice` et `initStatus`).

## À fournir ou à décider

- **Photos de cheveux en meilleure définition.** Les 5 premières photos reçues (balayage, blond, chignon, vitrine, façade) mesurent environ 200 × 270 px ; elles ont été agrandies ×3, ce qui les adoucit sans les rendre nettes. Le site les montre donc en petit format (tirages épinglés). Les 5 photos du salon reçues ensuite (`salon`, `comptoir`, `entree`, `lavage`, `devanture`, en `.webp`, 1120 px de large) sont nettes et servent aux grands formats. Avec des originaux de 1500 px ou plus pour les cheveux, il suffit de remplacer les fichiers de `assets/img/`.
- **Fichiers inutilisés** : les anciennes versions noir et blanc `assets/img/*-bw.jpg` ne sont plus référencées ; elles peuvent être supprimées du dépôt.
- **Vidéo du hero** : non réalisée (aucun outil de génération vidéo n'était disponible). Le hero fonctionne avec des photos ; si une vidéo 16:9 est fournie, elle se glisse dans `.hero__bg` (`autoplay muted loop playsinline`, image de secours déjà en place).
- **Nom de domaine** : une fois connu, ajouter `<link rel="canonical">`, `og:image`, `og:url` et les champs `url` et `image` des données structurées (ils nécessitent une URL absolue).
- **Mentions légales / politique de confidentialité** : à fournir par le salon ; non rédigées.
- **Google Maps** : l'iframe est chargée depuis `google.com/maps` (sans clé d'API). Un repli affichant l'adresse est présent derrière.

## Structure

```
index.html              page unique
assets/css/style.css    styles (jetons de design en tête de fichier)
assets/js/main.js       animations et interactions
assets/vendor/          GSAP 3.15.1 (ScrollTrigger, SplitText, Draggable), Lenis 1.3.27
assets/fonts/           polices (woff2, sous-ensemble latin)
assets/img/             photos, textures de papier (crème, kraft, sauge, ticket), ardoise, grain, favicon
.claude/skills/         skills de design installés dans le projet
```

## Licences des composants

GSAP : licence standard GSAP (gratuite, plugins inclus). Lenis : MIT. Holtwood One SC, Libre Franklin, Covered By Your Grace : SIL OFL 1.1. Special Elite : Apache 2.0.
