# TinySpec: Rapport de dérive — la réponse de « Piqueray · FAQ » devient une zone libre (client, spec 007)

**Branch**: `main` (document seul, aucun code ni JSON touché ici)
**Date**: 2026-11-26
**Status**: écrit côté client dans `psbe-piqueray_srl` (spec `specs/007-faq-reponse-libre/`, module `19.0.1.33.0`, commits `d8beee9` et `be2df06` sur la branche `wool-warlock-76f92c2f`) ; pas encore en prod. Le rapatriement du code ici reste à faire
**Complexity**: small

## What

Demande du client, 26/11/2026 : composer librement la réponse d'une question de FAQ (texte, listes, liens, vidéo,
image, bouton, accordéon), comme la réponse de l'accordéon natif d'Odoo. Le même jour, une vidéo YouTube déposée dans
une question de `/depannage-sav` avait atterri **à côté du titre** : nos racines sont fermées par sélecteur, et Odoo
proposait une zone de dépôt à côté de leurs `h2`/`h3`.

Le code est écrit dans le dépôt client (`src/piqueray_ds/`), pas ici : l'addon d'ici est en `19.0.1.20.0`, celui du
client en `19.0.1.33.0` ; régénérer depuis ce dépôt écraserait la prod (même situation que
`derive-client-boutique-portail-icones.md`). Ce fichier nomme l'écart pour que la prochaine resynchronisation ne
l'efface pas sans le savoir.

## La zone libre

- **Où** : la part `contenu` de `ds.accordion-row`, **quand elle est composée par `ds.faq`** (grande taille). La même
  part composée par `ds.texte-seo` (petite taille) reste du texte simple : inchangée.
- **Forme** : `<div class="accordion-row__Contenu" data-pqr-part="contenu" data-pqr-zone="libre"><p>…</p>…</div>`,
  sans `o_pqr_editable` ni `data-pqr-marks`. Le bouton `trigger` est placé **avant** la réponse.
- **Marqueur** : `data-pqr-zone="libre"` est l'unique marqueur de zone libre ; toutes les exceptions ci-dessous se
  lisent sur lui.

## Exceptions nommées aux règles de la spec 019

| Règle 019 | Ce qu'elle dit | Exception pour la zone libre |
|---|---|---|
| FR-008 | texte riche limité aux marques contractuelles | la zone reçoit la barre standard d'Odoo (titres, listes, liens, couleurs…) ; `rich_text_guard` ne la traite plus |
| FR-009 | structure intérieure verrouillée | un contenu déposé dans la zone se supprime, se duplique et se déplace ; la zone elle-même reste verrouillée, la rangée aussi |
| FR-023 | contenu public passif | la zone accepte ce que le reste de la page accepte, y compris le bloc « Code intégré » d'Odoo, avec les mêmes droits d'éditeur |

Hors zone, le dépôt est **fermé** dans les 15 racines par la ressource native `filter_for_sibling_dropzone_predicates`
(nouvelle, côté plugin), et le `nav` des contrôles de « Produits e-commerce » reçoit la classe `o_not_editable`
(le dépôt « dedans » d'Odoo vise tout `nav`).

## Ce qui est à inscrire ici au rapatriement

- `integrations/odoo/config/adaptation-registry.json` : l'adaptation **`ODOO-046-FAQ-REPONSE-LIBRE`** (bloc
  `odoo-bridge.css` : `.s_pqr_faq .accordion-row__Contenu { position: relative; }`, la réponse se peint au-dessus du
  bouton qui couvre la rangée). `npm run odoo:derivation:check` refuse un bloc sans entrée.
- `integrations/odoo/config/faq.authoring.json` : la ligne `contenu` (`faq-ctl-faq-accordio-ow-accordion-row-contenu`,
  aujourd'hui `fixed-by-composition` / `plain-text`) devient une zone libre — vocabulaire à créer, le schéma ne connaît
  pas de `contentKind` « libre ».
- `responsive/faq.pqr.css` : **fait code-only (4)**, texte libre de la réponse (écart régulier entre blocs, liens noir
  bleuté soulignés — l'orange ne tient que 2,4:1 sur le blanc —, sous-titres à la taille `lead` en gras, médias et
  tableaux à `max-width: 100%`). Jetons `--pqr-*` seulement.

## Fichiers du client à rapatrier

| Fichier (`src/piqueray_ds/`) | Changement |
|---|---|
| `__manifest__.py` | version `19.0.1.33.0` ; bundle `web.assets_tests` (tour public) |
| `views/components.xml` | `faq_accordion_row` : bouton avant la réponse, réponse en zone libre ; `nav.carousel-controls` en `o_not_editable` |
| `static/src/js/authoring.js` | `PIQUERAY_FREE_ZONE`, `inFreeZone`, verrou des descendants hors zone, poignée, filtre de dépôt, `normalizeFreeZones`, `normalizeClosedNavs` ; réponse sortie de `FAQ_RICH_TEXT` |
| `static/src/js/odoo19_compat.js` | outils d'image natifs rendus aux images de la zone libre |
| `static/src/xml/authoring.xml` | phrase d'aide du panneau de question |
| `static/src/css/odoo-bridge.css` | bloc `ODOO-046-FAQ-REPONSE-LIBRE` |
| `static/src/css/responsive/faq.pqr.css` | fait code-only (4) |
| `faq_libre.py`, `models/ir_ui_view.py`, `migrations/19.0.1.33.0/` | mise en règle des FAQ déjà publiées et à chaque enregistrement (aucun équivalent ici : propre au client) |
| `tests/`, `static/tests/tours/faq_reponse_libre.js` | premiers tests automatisés du module client |

## Ce qui est à trancher à la source (Figma / contrats)

- `ds.accordion-row` : une part `contenu` « libre » quand le parent est `ds.faq`. Soit une variante du contrat, soit une
  propriété de composition dans `ds.faq` ; le vocabulaire actuel n'a ni l'une ni l'autre.
- Apparence du texte libre (lien, sous-titre, écart) : aujourd'hui écrite à la main ; un jeton « lien » manque dans
  `tokens.pqr.css`.

## Done When

- [x] Ce rapport
- [ ] Client : spec 007 livrée en prod
- [ ] Ici : blocs rapatriés, `ODOO-046` inscrit au registre, `faq.authoring.json` mis à jour, `npm run odoo:derivation:check` vert
- [ ] Contrat `ds.accordion-row` / `ds.faq` tranché
