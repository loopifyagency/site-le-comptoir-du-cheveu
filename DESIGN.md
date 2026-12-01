# Design — Le Comptoir Du Cheveu

Surface : site vitrine (mode Persuade). Action principale : prendre rendez-vous (Planity ou téléphone).

## Thèse

Un bistrot en plein jour : lumineux, rustique, un peu vintage. Le salon a du bois de pin, des ampoules à filament, des murs verts, du cuir patiné et un vrai comptoir ; le site en reprend les matières.
Refus : le salon « élégant » (serif fin, pastel glacé) et le noir total.

## Monde visuel

- **Fil rouge** : le pointillé (points de conduite des menus, ligne de coupe, perforations, bords de boutons, focus).
- **Papier** : fonds crème, kraft et sauge pâle, avec fibres et rousseurs légères (`assets/img/plaster.jpg`, `kraft.jpg`, `sage.jpg`), grain de tirage, vignettage doux sur le hero.
- **Ardoises** : les tarifs et les avis restent sur des ardoises noires (`assets/img/slate.jpg`) accrochées au mur clair ; le pied de page est le seul grand aplat sombre.
- **Tirages et scotch** : photos en couleur, bordure papier, scotch kraft, ombres brunes chaudes (jamais noires).
- **Lumière** : lampes suspendues avec halo ambré ; la « lampe de comptoir » suit le curseur et révèle des notes manuscrites cachées.
- **Couleur** : celle des photos (bois, cuir, vert sauge, cheveux) ; dans l'interface, uniquement encre, papier et laiton.

## Jetons

| Rôle | Nom | Valeur |
|---|---|---|
| Fond de page | crème | `#f7f0de` |
| Fond kraft | kraft | `#e7d5ae` |
| Fond sauge | sauge | `#dce2c6` |
| Texte, traits | encre | `#1f1a14` |
| Texte secondaire sur clair (≥ 4,9:1) | encre douce | `#66594a` |
| Notes manuscrites, intertitres | laiton | `#8f5f1f` |
| Tirages, ticket | papier | `#fbf6e9` |
| Ardoises, pied de page | ardoise | `#14110e` |
| Texte secondaire sur ardoise (7,5:1) | cendre | `#aaa296` |
| Texte sur ardoise | craie | `#f4eddc` |

Typographies : Holtwood One SC (titres, majuscules, très grandes tailles), Libre Franklin 400/700 (texte, 17 px, interligne 1,6), Covered By Your Grace (notes manuscrites), Special Elite (ticket, données).

Mouvement : courbes `expo.out` / `expo.inOut` / `power3`, jamais linéaires hors scrub ; priorité à `transform` et `opacity` ; états de départ posés par JavaScript (le contenu reste visible si le script échoue) ; `prefers-reduced-motion` respecté.

## Signatures

1. Préchargeur : des ciseaux coupent le pointillé sur du papier kraft, l'écran s'ouvre en deux.
2. Hero : la lampe de comptoir révèle des notes manuscrites cachées sur le papier.
3. La carte : ardoises en défilement horizontal piloté par le scroll.
4. Le ticket de caisse qui s'imprime sur fond kraft, chiffres comptés.
5. Galerie : tirages en couleur puis grandes vues du salon.
