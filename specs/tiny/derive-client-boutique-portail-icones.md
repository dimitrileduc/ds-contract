# TinySpec: Rapport de dérive — le dépôt client a pris cinq blocs d'avance (boutique, portail, thème, icônes, seuil du menu)

**Branch**: `main` (document seul, aucun code touché ici)
**Date**: 2026-09-18
**Status**: rapport écrit ; côté client tout est **en prod depuis le 18/09/2026 09:12** (`19.0.1.31.0`, `main` fusionnée, 044/045 réexprimés sur 1200). Le rapatriement du code ici reste à faire
**Complexity**: small

## What

Entre le 16 et le 18 septembre, le dépôt client `psbe-piqueray_srl` (branche `feat/website-ds`, fusionnée sur `main`
et déployée le 18/09) a écrit dans `src/piqueray_ds/` cinq blocs manuels que ce dépôt ne connaît pas. Décision owner du 17/09 : faire vite, **sans
repasser par la gouvernance**, et documenter l'écart. Ce fichier est cet écart, nommé bloc par bloc, pour que la
prochaine resynchronisation DS → client ne les efface pas sans le savoir.

Ce que l'addon d'ici (`19.0.1.20.0`) ignore déjà, et qui n'est pas de cette passe : les migrations client 22 à 27,
`models/website.py` (liens du pied), `data/legal_pages.xml`, `data/routes_retirees.xml`, `cgv_texte.py` (pages légales
du 16/09), et le bloc `ODOO-043-PRODUITS-DYNAMIQUE` (contrat `ds.produits-ecommerce` 3.0.0, `website_sale` en dépendance
directe, 18/09, autre passe).

## Les cinq blocs

| Bloc | Fichiers côté client | Ce qu'il fait | Contrat touché |
|---|---|---|---|
| `ODOO-040-HEADER-FIXE-AU-SCROLL` | `odoo-bridge.css` ; `views/header.xml` (`website.header_visibility_standard` réactivée) | Barre fixée et sombre une fois la page défilée — effet « Standard » d'Odoo, seuil 300 px codé en dur | `ds.header` (comportement hors contrat) |
| `ODOO-041-BOUTIQUE-ET-PORTAIL` | `odoo-bridge.css` (≈250 lignes) | Habillage des pages natives `/shop*`, `/my*` : un seul bouton plein par écran, pas de majuscules, cibles 44 px, tuiles bleu clair. Guard `body:not(:has(#wrap.o_pqr_page))` | aucun — pages natives, hors gouvernance ; `ds.button` n'est pas dans l'énumération du registre |
| `ODOO-042` (thème) | `static/src/scss/primary_variables.scss` ; `__manifest__.py` (bundle `web._assets_primary_variables`) ; `hooks.py` (`THEME_COULEURS`, `THEME_VALEURS`, `_finalize_theme`) ; `scripts/appliquer_theme.py` | Palette, Montserrat, rayons et assises écrits **dans les réglages d'Odoo** (visibles dans l'onglet Thème, reprenables par le client). Geste de déploiement joué une fois, sous drapeau | jetons `color.*`, `font.*`, `radius.*` recopiés en valeurs Odoo |
| `ODOO-044-SEUIL-MENU` | `responsive/header.pqr.css`, `responsive/menu-mobile.pqr.css` | La nav passe en barre à **1290 px** (mesuré : six entrées à 32 + logo + deux icônes = 1311 px), le burger et le tiroir tiennent jusqu'à 1289.98. **Hors grille des breakpoints**, seuil du menu seulement | `ds.header`, `ds.menu-mobile` |
| `ODOO-045-HEADER-ICONES` | `views/header.xml` (gabarit `header_icons` + trois héritages natifs) ; `odoo-bridge.css` | Compte et panier reviennent dans la barre, sur `website_sale.header_cart_link`, `portal.user_dropdown`, `portal.user_sign_in` ; retour à la page d'origine après connexion ; menu du compte à l'allure de `ds.sous-menu` | `ds.header` 3.1.1 (**faux** : dit « sans icônes »), registre d'icônes 2.0.0 (`user`, `cart` réintroduits **hors registre**) |

## Préalable au rapatriement — levé le 18/09

Le 18/09 au matin la branche client était encore à `breakpoint.desktop` 992 alors que `main` (et la prod) étaient à 1200
depuis le 16/09 : `ODOO-044` / `ODOO-045` avaient été écrits contre 992. Depuis : `origin/main` fusionnée dans
`feat/website-ds`, les deux blocs réexprimés sur 1200 (fenêtre « burger conservé » 1200–1289.98, gouttière de la
notification 48 dès 768 et 89 dès 2000), revue de code passée (rendu unique des icônes, variantes `primary="True"` au lieu
d'héritages globaux, thème écrit par site), le tout en prod. Les blocs sont donc **stables** et portables tels quels.

Ce qui reste à faire ici, dans l'ordre : appendre 040, 041, 045 à `odoo-bridge.css`, 045 + la vue réactivée dans
`header.xml`, 044 dans les deux feuilles responsive, 042 (scss + manifest + hooks + script), et inscrire 040/041/045 au
`config/adaptation-registry.json` — `npm run odoo:derivation:check` refuse un bloc sans entrée. Deux points d'écriture à
trancher : `ODOO-041` n'a pas de racine dans l'énumération `rootContracts` (pages natives, `ds.button` absent) ;
`ODOO-042` n'est dans aucun fichier scanné (scss, py) — journal seulement.

## Ce qui est à trancher à la source (Figma / contrats)

- `ds.header` 3.1.1 dit « sans icônes » : le DOM en porte deux. Réviser le contrat (3.2.0) ou assumer l'écart par écrit.
- Registre d'icônes 2.0.0 : `user` et `cart` (nœud `2804:65652`, `solar:user-broken`, `mynaui:cart`) à réinscrire.
- La planche header `2543:5522` montre encore quatre entrées et « Contactez-nous » : Figma est en retard sur le code.
- Compteur du panier (orange, plein, 18 px) et menu du compte : inventés côté Odoo, dérivés des jetons, sans contrat.
- Seuil du menu 1290 : décision owner (« pas tout le site, juste le menu ») — reste hors grille, à écrire dans `ds.header`.

## Done When

- [x] Ce rapport, et la section du même jour dans `specs/tiny/vague-031/header.md`
- [x] Client : `origin/main` intégrée, 044/045 réexprimés sur 1200, boutique déployée le 18/09 (`specs/tiny/boutique-et-portail-ds-en-prod.md` côté client)
- [ ] Ici : blocs rapatriés et inscrits au registre, `npm run odoo:derivation:check` vert
- [ ] Contrat `ds.header` et registre d'icônes tranchés
