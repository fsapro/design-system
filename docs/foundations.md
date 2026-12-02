# Forma by FSA — fondations

Design system des apps web du lab, ordinateur d'abord : santé, sport, téléchargements, services, maison, notes… Thème **clair par défaut**, sombre dérivé des mêmes tokens sémantiques et appliqué selon le système ou `data-forma-theme`. Les deux thèmes sont soignés à parts égales : on consulte le matin comme le soir.
Version 2.0.0. L'ancienne peau Foundation est archivée dans `archive/foundation/`.

## Direction : instrument de bord

Forma 2 traite chaque écran comme un **instrument** : on vient y lire une valeur, vérifier un état, régler quelque chose. D'où quatre règles :

1. **La lecture d'abord.** Une vue a une valeur principale (`fx-hero`) lue en grand, en chiffres condensés ; les valeurs secondaires forment un relevé (`fx-readout`), pas une rangée de cartes identiques.
2. **Des filets, pas des ombres.** Les surfaces se séparent par des filets nets ; l'ombre est réservée à ce qui flotte (menu, fenêtre, tiroir).
3. **Une teinte par app.** Chaque app porte sa teinte d'action (`data-forma-app`) ; tout le reste — neutres, statuts, formes — est commun. On reconnaît l'app d'un coup d'œil, on reconnaît le lab partout.
4. **Un seul mouvement signé.** Une valeur qui vient d'être relevée se signale brièvement (`fx-fresh-value`). Rien d'autre ne bouge pour décorer.

## Principe

Deux niveaux, jamais court-circuités :

1. **Primitives** — les hex. Ils ne sont jamais écrits dans un composant.
2. **Sémantique** — `color.action`, `color.surface`, `color.text`… C'est la seule couche que consomment les composants, et la seule que remappe un changement de thème.

Conséquence : changer de thème ou de marque ne duplique aucun composant.

## Références Pantone

Forma 2 n'a pas de référence Pantone : ses teintes ont été calibrées à l'écran pour le contraste. Règle conservée pour toute référence future : un code TCX n'est indiqué que pour les hex **exactement** présents dans la palette de référence. Toute valeur ajustée (thème dark, correction de contraste, éclaircissement) est marquée « dérivé de <nom> » et porte `fsa.pantone: null` : elle n'a pas d'équivalent d'impression validé. Une même surface ne doit jamais partager un code avec une autre.

Pour un usage print rigoureux, il faudra faire établir les équivalents CMJN à partir des seuls hex exacts.

## Couleur — règles

- **Une teinte par app.** L'**accent** (`color.action`) ne dit qu'une chose : *ceci est actionnable*. Bouton, lien, focus, élément actif, série principale d'un graphe. Jamais décoratif. Sa teinte dépend de l'app : `data-forma-app` sur `<html>` (ou un sous-arbre) choisit parmi **signal** (orange, par défaut), **cobalt**, **violet**, **pétrole** et **graphite**. Chaque teinte remplace `action`, `action.hover`, `action.quiet` et `on.action` dans les deux thèmes ; elle est vérifiée en CI contre le fond, la surface, son fond creux et son encre.
- Une app choisit sa teinte une fois pour toutes ; une vue n'en mélange jamais deux.
- Les **neutres** sont des gris d'encre légèrement chauds, sans teinte de marque : c'est la teinte d'app qui porte l'identité, pas le fond.
- Un aplat de couleur porte toujours son token d'encre dédié (`on.action`, `on.danger`) — jamais du blanc en dur : en sombre les valeurs de statut sont des teintes claires, conçues pour être du texte, pas des fonds.
- Les **couleurs de statut** (succès, attention, critique, information, hors ligne) sont communes à toutes les apps et ne disent que l'état d'un objet. Elles n'habillent jamais un bouton, sauf action destructive.
- Les **catégorielles** (12 teintes) ne servent qu'à la data-viz. Aucune ne doit être réutilisée pour un statut ou une action. La première série d'un graphe prend la teinte de l'app.
- L'**échelle séquentielle** est une rampe d'encre neutre : une intensité se lit en valeur, pas en couleur.
- « Absence de résultat » n'est **jamais** vert. Une absence n'est pas une conformité.

## Contrastes vérifiés

Ratios WCAG 2.1 calculés sur les valeurs réelles des deux thèmes. Chaque token de texte est testé contre **tous** les fonds sur lesquels il apparaît réellement — fond de page, surface, surface creuse et fond de badge composité (14 % de saturation sur surface) — et calibré sur le pire cas, pas sur le blanc.

| Paire | Dark | | Light | |
| --- | --- | --- | --- | --- |
| Texte sur fond | 16.59 | AA | 16.87 | AA |
| Texte sur surface | 15.30 | AA | 18.74 | AA |
| Texte secondaire sur surface | 8.71 | AA | 8.90 | AA |
| Texte secondaire sur surface creuse | 7.91 | AA | 7.45 | AA |
| Métadonnée sur fond | 6.54 | AA | 5.44 | AA |
| Métadonnée sur surface | 6.03 | AA | 6.04 | AA |
| Métadonnée sur surface creuse | 5.47 | AA | 5.06 | AA |
| Action sur fond | 7.66 | AA | 5.11 | AA |
| Action sur surface | 7.07 | AA | 5.67 | AA |
| Action sur fond sélectionné | 6.07 | AA | 4.82 | AA |
| Texte sur aplat d'action | 7.56 | AA | 5.67 | AA |
| Texte sur aplat destructif | 7.19 | AA | 6.50 | AA |
| Succès sur surface | 8.02 | AA | 6.38 | AA |
| Succès sur fond de badge | 6.24 | AA | 5.21 | AA |
| Attention sur fond de badge | 6.91 | AA | 4.86 | AA |
| Critique sur fond de badge | 5.41 | AA | 5.14 | AA |
| Information sur fond de badge | 6.27 | AA | 5.26 | AA |

**Texte** : cible **AA (4,5:1)** sur tous les fonds, métadonnées comprises — aucune exception. Vérification automatisée en CI.

**Bords non-texte** : deux niveaux. Les **contours de contrôle** (champ, case, bouton secondaire : `border.control`) atteignent **3:1** contre la surface et le fond, comme l'exige WCAG 2.1 pour un élément d'interface. Les **filets structurels** (séparations de cartes et de tables : `border`, `border.subtle`) gardent un seuil assumé de **1,3:1** : ils structurent sans jamais porter seuls une information. Tout vérifié en CI, teintes d'app comprises.

## Typographie

- `font.display` — **Archivo** en largeur condensée (`font.display-stretch` : 75 %) : titres de vue, valeur principale, chiffres clés. C'est la voix « instrument » : compacte, lisible de loin.
- `font.sans` — Archivo en largeur normale : interface, texte courant.
- `font.num` — Archivo, chiffres tabulaires (`.fx-num`) : valeurs chiffrées, colonnes de table.
- `font.mono` — IBM Plex Mono : tout identifiant, version, horodatage, clé technique. Jamais tronqué.

Archivo est une police variable libre (OFL) avec un axe de largeur (62–125) : une seule famille couvre le titrage condensé et le texte. À charger par l'app (Google Fonts ou fichiers auto-hébergés) ; sans elle, la pile retombe sur la police système.

- `type.figure` — 44px / 1 / 700, condensé — Valeur principale.
- `type.2xl` — 40px / 1.05 / 700, condensé — Titre de vue.
- `type.xl` — 30px / 1.1 / 700, condensé — Titre d'écran, de fenêtre.
- `type.lg` — 19px / 1.25 / 650 — Titre de section.
- `type.base` — 15px / 1.5 / 400 — Texte courant.
- `type.sm` — 13px / 1.4 / 400 — Libellé, tableau dense.
- `type.xs` — 12px / 1.45 / 400 — Métadonnée.
- `type.mono` — 13px / 1.5 / 400 — Identifiant.

Minimum absolu : 12 px, réservé aux métadonnées. Les en-têtes de table sont en petites capitales espacées (11,5 px, seule exception, toujours en `text.muted`).

## Espace, formes, élévation

- Base **4 px** : 4px · 8px · 12px · 16px · 24px · 32px · 48px.
- Rayons : contrôles **4 px**, surfaces **6 px**, pastilles **999 px** (avatars, points d'état). Des angles francs : un instrument, pas un jouet.
- Hauteur de contrôle : **36 px** ; densité moyenne, contenu limité à 1440 px.
- Élévation : **aucune ombre** sur les cartes (`elevation.1: none`) ; un filet de 1 px les sépare du fond. Ombre moyenne pour menus et panneaux (`elevation.2`), forte pour fenêtres et tiroirs (`elevation.3`).
- Contours de contrôle : `border.control`, plus marqué que les filets (3:1), pour qu'un champ se repère sans hésiter.
- Animation : `motion.fast` 120 ms, `motion.normal` 200 ms, `motion.slow` 320 ms ; nulles si mouvement réduit.
- Largeurs : 1280 px et plus, menu ouvert ; 1024 à 1279 px, menu réduit ; sous 1024 px, menu en tiroir et une colonne. Rien ne déborde horizontalement à 390 px (les tables défilent dans leur carte).

## Iconographie

Style Lucide : trait 1,8 px, 18 px par défaut (16 px dans les menus), bouts arrondis. Une icône ne porte **jamais** une couleur de statut : elle hérite de `currentColor`.

## Patterns de signature

Deux patterns hérités, toujours disponibles pour les écrans qui affichent des assertions vérifiables :

1. **Provenance** — toute assertion affiche règle, version, exécution et horodatage. Une occurrence sans provenance ne s'affiche pas.
2. **Absence** — un écran sans résultat explique *pourquoi* (règle sans résultat, hors périmètre, non publiée, objet non couvert) et ne présente jamais l'absence comme une conformité.

## Décisions écartées

- **Un seul accent pour toutes les apps** (Directoire Blue `#2D6296`, v1.x) — remplacé en v2.0.0 par une teinte par app : un accent unique rendait toutes les apps interchangeables (critique impeccable, décembre 2026).
- **Bord + ombre légère sur les cartes** (v1.x) — remplacé par les filets : l'ombre douce généralisée était la marque d'un tableau de bord générique.
- **Direction « lumière chaude »** — écartée : elle ancrait l'identité sur la domotique, alors que Forma sert toutes les apps du lab.
- **IBM Plex Sans** (texte et chiffres, v1.x) — remplacée par Archivo pour disposer d'un titrage condensé dans la même famille. Plex Mono reste pour les identifiants.
- **Peau Foundation** (dense, sombre par défaut, angles francs) — peau par défaut jusqu'à la v0.5.0, remplacée en v1.0.0 (décision D9). Archivée dans `archive/foundation/`.
- **Peau Atelier** (neutres chauds, teal minéral) — archivée dans les sources.
- **Skin C** — calque d'un système tiers, jamais repris comme fondation.
- **Stack Sans / Stack Sans Notch** — licence OFL compatible, mais police de marque d'un tiers : écartée pour éviter un système lu comme un dérivé.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `tokens/forma.tokens.json` | Source unique, format DTCG. Toute valeur part d'ici. |
| `dist/forma.css`, `dist/forma.js`, `dist/forma.echarts.js` | Générés depuis les tokens et `src/`, non éditables. |
| `docs/foundations.md` | Ce document : règles d'usage et gouvernance. |
| `docs/usage.md` | Catalogue des classes, comportements, graphes, rédaction. |
| `docs/index.html` | Démonstration rendue par le paquet. |
| `catalog/forma.catalog.json` | Inventaire : ce que Forma fournit, réserve ou ne couvre pas. |
| `CHANGELOG.md` | Contrat de version. |
