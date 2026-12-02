# Changelog — Forma by FSA

Format : [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/). Versionnage sémantique appliqué aux **tokens**, pas au code :

- **Majeur** — un token sémantique est supprimé ou renommé, ou une règle d'usage change de sens.
- **Mineur** — un token est ajouté, une valeur change sans casser l'usage.
- **Correctif** — correction de contraste, de référence Pantone, de documentation.

## [Non publié]

## [2.0.0] — proposé, en attente de validation

Forma 2, direction « instrument de bord » (avenant PRD v1.4, décision D10 proposée). **Version majeure** : une app sur `v1.x` n'est pas touchée tant qu'elle garde son tag.

### Modifié (rupture)
- **Une teinte par app** remplace « un seul accent » : `data-forma-app="signal|cobalt|violet|petrole|graphite"` remplace `action`, `action.hover`, `action.quiet` et `on.action` dans les deux thèmes. Sans attribut : `signal` (orange `#bb3909` en clair, `#ff7d45` en sombre). L'ancien bleu Directoire `#2d6296` disparaît.
- **Neutres** : gris d'encre (fond clair `#f3f3f1`, sombre `#0c0d0e`), texte, bords et statuts recalibrés.
- **Typographie** : Archivo remplace IBM Plex Sans (texte et chiffres) ; titres de vue, de fenêtre, d'écran vide et valeurs en Archivo condensé (`font-stretch: 75%`). Nouvelle échelle (`type.2xl` 40 px, `type.xl` 30 px, `type.lg` 19 px, `type.xs` 12 px). L'app doit charger Archivo (voir README).
- **Formes** : rayons 4 px (contrôles) et 6 px (surfaces) au lieu de 8 / 12 ; badges à angles francs ; cartes sans ombre (`elevation.1: none`), séparées par des filets ; en-têtes de table en capitales espacées.
- **Chiffre clé** `.fx-kpi` : sous un filet d'encre, valeur en `type.figure`.
- **Échelle séquentielle** : rampe d'encre neutre au lieu d'une rampe teintée.
- **Valeur lue des variables d'action** : `getComputedStyle(el).getPropertyValue('--forma-color-action')` (et `-hover`, `-quiet`, `on-action`) renvoie désormais la couleur entourée d'espaces. `color`, `background` et `color-mix()` n'en sont pas affectés ; un code qui compare la chaîne ou lui accole un suffixe doit faire `.trim()`, ou lire `@fsapro/forma` (tokens JS).
- **Thème ECharts** : la première série et l'action suivent la teinte de l'app (`formaTheme({ app })` ou `<html data-forma-app>`) ; les catégorielles trop proches de la teinte (ΔE < 25) sont retirées de la série de couleurs.

### Ajouté
- Tokens `color.app.*`, `color.theme.*.border.control` (contours de contrôle à 3:1), `font.display`, `font.display-stretch`, `typography.figure`.
- Classes `fx-hero` (lecture principale), `fx-readout` (relevé de chiffres clés), `fx-fresh-value[data-updated]` (seul mouvement signé).
- Habillage des surfaces du navigateur : `accent-color`, curseur, sélection, barres de défilement.
- Contrôle de contraste étendu : `border.control` et chaque teinte d'app dans les deux thèmes (90 paires).

### Corrigé
- Démonstration sans débordement horizontal à 390 px : sous 1024 px, une carte qui contient une table défile horizontalement ; elle sert d'ancre aux libellés masqués ; segments et actions d'en-tête de page ne débordent plus.
- Teinte d'app et thème s'imbriquent dans n'importe quel ordre (app sur `<html>` et thème sur un sous-arbre, ou l'inverse) : l'action est recalculée sur chaque élément qui porte `data-forma-theme` ou `data-forma-app`, d'après le thème et l'app les plus proches.
- Démonstration : glyphes unicode remplacés par des icônes SVG (jetons, pagination) ; compteurs et pagination cohérents.

## [1.0.0] — 2026-11-22

Forma devient le design system des apps web du lab : l'ex-peau Lab remplace Foundation (décision D9, PRD v1.3). **Version majeure** : une app sur `v0.4.0` ou `v0.5.0` n'est pas touchée tant qu'elle garde son tag, et migre au cas par cas.

### Modifié (rupture)
- **Valeurs de base** = celles de Lab : clair par défaut (sombre selon le système ou `data-forma-theme`), palette sombre recalibrée, rayons 8 / 12 px, hauteur de contrôle 36 px, ombres à 3 niveaux, `font.num` en IBM Plex Sans à chiffres tabulaires. Les noms de tokens ne changent pas, leurs valeurs si.
- **Formes des composants** : celles de Lab deviennent la base (badge et jeton en pastille, segments groupés, en-têtes de table sans capitales, menus et fenêtres arrondis).
- **`forma.js`** : thème clair par défaut. **Thème ECharts** : palettes clair / sombre seulement ; l'option `skin` de `formaTheme()` / `formaPalette()` disparaît.
- **Démonstration** : `docs/lab.html` devient `docs/index.html`.

### Retiré
- Peau **Foundation** (tokens, CSS, galerie), archivée dans `archive/foundation/` ; sous-arbre `skin.lab` des tokens ; attribut `data-forma-skin` (sans effet, toléré) ; clés `lab.*` du module `@fsapro/forma`.

### Corrigé (écarts avec la peau Lab de v0.5.0)
- **Échelle séquentielle claire** : la v0.5.0 numérotait par erreur l'échelle Lab claire de `seq-0` à `seq-6`. Elle revient à `--forma-color-viz-seq-1..7` (comme Foundation et le module JS) : une app Lab v0.5.0 qui utilisait ces variables doit décaler ses indices de 1.
- **Bouton désactivé au survol** : il garde son fond et son encre (primaire, destructif, secondaire, discret) ; le survol d'un bouton destructif actif garde son fond rouge.
- **Champ dans `.fx-search`** : le champ intérieur reste sans hauteur ni marge propres (forme compacte d'origine), au lieu de 38 px avec marges.

### Ajouté
- Token `color.viz.sequentialDark` (échelle séquentielle sombre, plus fort = plus clair).
- Module `@fsapro/forma` : valeurs sombres des ombres et de l'échelle séquentielle, `theme.dark.elevation.1..3` et `theme.dark.color.viz.seq.1..5` (remplacent `lab.dark.*`).

## [0.5.0] — 2026-11-22

### Ajouté
- **Peau Lab** (`data-forma-skin="lab"`) pour les apps web du lab, ordinateur d'abord : surfaces 12 px, contrôles 8 px, bord + ombre légère, clair par défaut et sombre selon le système, palette sombre recalibrée (bords à 1,85:1, texte adouci), un seul accent. Les tokens de la peau (`skin.lab`) ne portent que les écarts à Foundation.
- **Tokens communs** : `color.offline`, `color.scrim`, `elevation.3`, `motion.fast/normal/slow`, `easing.standard/exit` (nuls si mouvement réduit).
- **Coque d'application** `fx-shell` : barre haute, menu latéral rétractable avec point « nouveau » en mode réduit, tiroir sous 1024 px, version en pied.
- **Composants** : grille de tableau de bord, en-tête de page, chiffre clé, indicateur d'état, progression, curseur, avatar, fraîcheur des données, panneau de notifications, tiroir et fenêtre sur `<dialog>`, conteneur de graphe, écrans de connexion (Google seul) et d'accès refusé, icône d'état.
- **`forma.js`** (`@fsapro/forma/forma.js`), sans dépendance : thème mémorisé, menu latéral, menus au clavier, fenêtres et tiroirs.
- **Thème ECharts** et six fiches de graphes (`@fsapro/forma/echarts`), générés depuis les tokens : `trendTarget`, `kpiTrend`, `calendarHeatmap`, `lineTime`, `barCompare`, `shareDonut`, formats français.
- **Inventaire** `catalog/forma.catalog.json`, exporté en `@fsapro/forma/catalog.json`, vérifié en CI par `build/check-catalog.mjs` ; règle « Forma d'abord » dans le README.
- Contrastes AA vérifiés en CI pour les deux thèmes de la peau Lab ; tableau Lab dans `docs/foundations.md`.
- Démonstration `docs/lab.html`, rendue par le paquet lui-même.

### Modifié
- Variables de la peau Foundation inchangées (ajouts seulement). Trois règles touchent des classes existantes sans `data-forma-skin` : `.fx-root [hidden]` force `display: none` (un menu `hidden` restait visible si sa classe fixait un `display`) ; `<dialog class="fx-modal">` reçoit marges, largeur maximale, couleur, voile (`--forma-color-scrim`), animation d'entrée, et reste masqué fermé ; les durées `motion` passent à 0 sous `prefers-reduced-motion`, sous-arbres `data-forma-theme` compris.

### Décidé
- Moteur de graphes unique : Apache ECharts (Florent, 2026-11-22). Connexion Google seule, un seul accent pour toutes les apps (Florent, 2026-11-22).

## [0.4.0] — 2026-07-26

### Corrigé
- **Contrastes WCAG AA** : cinq paires échouées ramenées au seuil. Ajustements minimaux : `dark action` (+3 green), `dark success/danger/info` (+1–7), `light border` (-1). Tous les 17 pairs × 2 thèmes passent AA (4,5:1 texte) ou 1,3:1 (non-texte).
- **Documentation exacte** : tableau de contrastes dans `docs/foundations.md` régénéré automatiquement ; CI vérifie la divergence. Prose recalibrée : seuil non-texte de 1,3:1 explicitement documenté comme inférieur au 3:1 de WCAG 2.1.
- **Installation prouvée** : job CI `npm pack` + vérification des points d'entrée (CSS, tokens module) sur chaque PR.

### Ajouté
- **Cycle de vie des tokens** : règle dans README explicite — besoin général → PR upstream, besoin local → variable préfixée au projet.

## [0.3.0] — 2026-07-26

### Ajouté
- **Le dépôt devient consommable** : `dist/forma.css` (tokens + composants), `dist/forma.tokens.js`, `package.json` avec points d'entrée, installation `npm i github:fsapro/design-system#v0.3.0`.
- Build sans dépendance : `build/build-tokens.mjs` régénère `dist/` depuis `tokens/forma.tokens.json`.
- Contrôle de contraste automatisé : `build/check-contrast.mjs` (17 paires × 2 thèmes), bloquant en CI.
- CI GitHub Actions : `dist/` doit être synchronisé avec les tokens, et tous les contrastes atteindre AA.
- Documentation vivante `docs/index.html`, rendue par le CSS distribué lui-même, et catalogue des classes `docs/usage.md`.
- Bascule de thème par `data-forma-theme`, avec suivi de `prefers-color-scheme` par défaut.
- Deux écrans de démonstration pleine page (`Ecrans Foundation.dc.html`) : registre d'occurrences et fiche de provenance, thèmes dark/light, densité pilotable.
- Section **Révélés par les écrans** : onze pièces arrêtées à partir de l'usage réel — navigation latérale à groupes et compteurs, barre de filtres (segments + jetons), en-tête de table triable, ligne sélectionnée, squelette de chargement, barre de sélection en masse, pagination, champs (libellé / aide / erreur), plage de dates monospace, toast, infobulle.

### Décidé
- Rayon **3 px** sur tous les contrôles denses de la peau Foundation (`r1 = r2 = 3px`) ; le rayon 6 px reste aux conteneurs.
- L'item actif de navigation et le segment actif utilisent l'accent **creux** (`action.quiet`), jamais l'aplat plein — l'aplat reste réservé à l'action primaire.
- L'infobulle ne porte que du contexte ; toute information nécessaire à la décision reste dans le flux.

## [0.2.0] — 2026-07-25

### Ajouté
- Fondation complète de la peau **Foundation** : couche sémantique à deux niveaux, thèmes dark et light.
- Palette Pantone TCX de référence sur toutes les valeurs fixes, exposée en `$extensions.fsa.pantone`.
- Data-viz : 12 teintes catégorielles et une échelle séquentielle de 7 pas dérivée de l'accent.
- Token `font.num` pour les valeurs chiffrées des cartes de statistiques.
- Sources générées : `tokens.json` (DTCG) et `tokens.css`.

### Modifié
- Renommage du système en **Forma by FSA** ; la peau s'appelle désormais **Foundation** (anciennement « Registre »).
- Typographie arrêtée sur l'appariement **T2** : IBM Plex Sans + IBM Plex Mono (anciennement Public Sans).
- **Dark** devient le thème par défaut.

### Retiré
- Peau **Atelier** : archivée dans les sources, plus exposée dans l'interface.
- Pistes **Stack Sans** et **Stack Sans Notch** : écartées (police de marque d'un tiers).

### Ajouté (0.2.0, suite)
- Token sémantique `on.danger` (dark `#20100C`, light `#FFFFFF`) : les aplats destructifs ne portent plus de blanc en dur, qui échouait l'AA en dark (3,09:1).

### Corrigé
- Palette **light** recalibrée contre le pire fond réel (surface creuse `#EFEFEC`, fond de badge composité `~#E0E0E0`) et non plus contre le blanc : `text.faint` → `#6D6D65`, `success` → `#396E44`, `warning` → `#7E5B0F`. Corrige 47 textes sous le seuil AA.
- Table de contrastes étendue de 9 à 14 paires : `text.faint` sur fond et sur surface creuse, textes de statut sur fond de badge.
- Convention Pantone : code TCX réservé aux hex exacts de la palette ; toute valeur ajustée est marquée « dérivé de <nom> » avec `fsa.pantone: null`. Supprime les codes partagés à tort entre plusieurs surfaces.
- Contrastes portés à AA sur **toutes** les paires de texte : `text.faint` (light `#77776F`, dark `#9A9A92`) et `warning` light (`#8A6410`).

### Décidé sans changement
- `color.action` reste **Directoire Blue #2D6296** après benchmark de 13 accents alternatifs.

## [0.1.0] — 2026-07-25

### Ajouté
- Import des peaux A (Atelier) et B (Registre) depuis `fsapro/design-system@master`, valeurs verbatim.
- Skin C écarté : calque d'un système tiers.
