# TinySpec: `breakpoint.desktop` 992 → 1200 — la maquette Desktop n'est plus affichée sous sa largeur

**Branch**: `fix-menu-breakpoint` (à jour sur `main` `62f31ce8`)
**Date**: 2026-09-16
**Status**: done — DS `4bc7342f`, client `761f8f1` déployé en prod le 2026-09-16 à 13:28 (agent Superset, mesuré au navigateur) ; restes tranchés par l'owner le 2026-09-16, fusionné dans `main`
**Complexity**: small

## What

Le mode Desktop (maquette 1200) commence à 1200 px au lieu de 992. Décision owner du 2026-09-16, après mesure :
entre 992 et 1146 px la nav du header (6 entrées, 870 px dans le master Figma `2732:12094`) chevauche le logo, et le
site en ligne replie les entrées sur 2 ou 3 lignes jusqu'à 1140 px (mesuré à 13 largeurs sur `piqueray-srl.odoo.com`).
Ce n'est pas un défaut de code : le seuil affichait un dessin fait pour 1200 dès 992.

1200 est le palier `xl` de Bootstrap 5.3 (retour au référentiel choisi en 027 R6). Familles d'écrans : aucun portable ne
rend entre 992 et 1199 en réglage d'usine (MacBook 1280 → 1728, PC 1280 / 1366 / 1536) ; les iPad en paysage (1133 → 1194)
reçoivent désormais la Tablette (burger + tiroir tactile) au lieu d'une nav de bureau qui débordait. Le seuil est posé
ENTRE deux familles, comme pour Wide 2000.

Même recette que `breakpoint-wide-2000.md` (ce matin) ; la valeur vit ici, le dépôt client reçoit le commit en patch.

## Context

| File | Role |
|------|------|
| `tokens/primitives.tokens.json` | Modifié — `breakpoint.desktop.$value` 992px → 1200px + `$description` datée (cause mesurée, familles) |
| `tokens/modes/viewport.desktop.tokens.json` | Modifié — `$description` cite 992 |
| `src/styles/tokens.css`, `src/components/*`, `tokens.pqr.css` (×2) | Générés par `npm run build` |
| `integrations/odoo/addons/piqueray_ds/static/src/css/{odoo-bridge,responsive}.pqr.css` + `responsive/*.pqr.css` | Modifiés à la main — **22 fichiers**, 36 `min-width: 992px` → 1200, 9 `max-width: 991.98px` → 1199.98, commentaires « 992 » suivis |
| `responsive/{sav,footer}.pqr.css` | Modifiés — les 2 bornes `max-width: 1599.98px` « Desktop seul » oubliées ce matin passent à 1999.98 (entre 1600 et 1999 le mode est Desktop, la règle disparaissait) |
| `views/{header,footer,components}.xml`, `static/src/xml/authoring.xml`, `__manifest__.py` | Modifiés — commentaires seulement |
| `integrations/odoo/qa/scenarios/produits-ecommerce-carrousel.spec.mts` | Modifié — `largeur >= 992` → 1200 (seul test qui code le seuil) |
| `docs/03-token-pipeline.md`, `docs/16-mode-emploi-composant-vers-odoo.md` | Modifiés — paragraphe daté (03) ; gabarits et règles génériques (16), reçus datés conservés |
| `evals/golden.json` | Re-pin après le dernier build |
| `~/Documents/psbe-piqueray_srl/src/piqueray_ds` | Copie client — patch du commit DS (`git am -p4 --directory=src`) |

Hors périmètre, nommé : `evals/fixtures/responsive-hero-video/*` (paquets de décision de la spec 027, profil historique
`992-1400`, déjà laissés tels quels aux deux mouvements de Wide) ; Figma (les seuils ne sont pas des variables, témoins
inchangés) ; **les images** — `optimize-images.ts` taille `photo-sav` et `carte-reassurance` à 738 (834 − 96) alors que la
colonne unique Tablette montera à 1103 px à 1199 : à retailler et redéployer par SSH dans une passe à part (déjà 895 à 991
aujourd'hui, donc un défaut de degré, pas de nature).

## Requirements

1. `breakpoint.desktop` = `1200px` ; `tablette` 768 et `wide` 2000 inchangés.
2. Zéro `992px` / `991.98px` dans `src/styles/tokens.css`, `tokens.pqr.css` généré et les CSS manuelles du module ;
   zéro `1599.98px` dans les CSS manuelles.
3. Le scénario carrousel classe Desktop à partir de 1200.
4. `docs/03` porte le seuil daté avec l'historique 992 ; les gabarits de `docs/16` disent 1200 / 1199.98.
5. Portes vertes : `build`, `parity`, `emitters:check`, `tsc` ; `eval` = N/N live ou rouges identiques à `main`.
6. Mesuré sur instance jetable : à **1180** le burger et le tiroir (Tablette), à **1200** la nav sur une ligne (Desktop), à
   **1650** la ligne basse du footer et le CTA SAV gardent leur règle Desktop.
7. Dépôt client aligné par patch, `diff -rq` vide ; prod vérifiée par un agent après déploiement.

## Plan

1. Jeton + descriptions ; `npm run build`.
2. `perl -pi` sur les 22 CSS manuelles : `991.98` → `1199.98`, `992` (isolé) → `1200`, `1599.98` → `1999.98` ; grep vide.
3. Commentaires XML / manifeste ; scénario carrousel ; docs 03 et 16.
4. `golden:update` après le dernier build ; portes.
5. Instance jetable `piqueray-odoo-bp1200` (port 8113, ce worktree), seed restaurée, `-u piqueray_ds` ; captures 1180 / 1200 / 1650.
6. Commit ; patch client ; push prod (décision owner) ; agent de vérification sur le dépôt client.

## Tasks

- [x] Jeton + descriptions ; `npm run build`
- [x] **22** CSS manuelles (36 `min-width` → 1200, 9 bornes → 1199.98, 2 bornes → 1999.98) ; grep vide
- [x] Commentaires XML + manifeste ; scénario carrousel
- [x] `docs/03` (paragraphe daté) et `docs/16` (gabarits l. 128 / 132 / 431 / 440 + règles génériques ; les deux reçus datés l. 1036 / 1043 gardent 992, voulu)
- [x] `golden:update` puis `build · parity (0 écart neuf, l'icône `google-wordmark` AHEAD préexiste sur main) · emitters:check · tsc · odoo:module:check 23/23` verts ; eval **249/252**, les 3 rouges (`figma-text-styles-piqueray`, `computed-floor-gate`, `preservation-013-clobber-detected`) identiques à ceux de `main` ce matin — préexistants, hors périmètre
- [x] Captures 1180 / 1200 / 1650 sur instance jetable, instance arrêtée après
- [x] Commit DS `4bc7342f` ; patch client `761f8f1` (`git am -p4 --directory=src`), `diff -rq` vide sur `static/src/css`, `static/src/xml`, `views`, manifeste pour les lignes du patch (les écarts restants sont des ajouts propres au client : CGV, pages légales, migrations 22 → 27)
- [x] Push prod (décision owner, en journée) par l'agent Superset `d553655b` (Claude Opus, checkout local client) : push unique à **13:28:24** après rebase sur `10888cb` (header 19.0.1.28.0, poussé entre-temps depuis l'autre workspace), bundle neuf servi à **t = 16 s**, HTTP 200, aucun 503 vu. Mesuré sur `/` et `/portes-de-garage` : 1180 burger + nav absente ; 1200 / 1300 nav sur une ligne (6 entrées à 16 px), pas de défilement horizontal ; 1650 CTA SAV 279 ; 2000 padding 89. Contre-mesure de l'orchestrateur à 1100 / 1180 / 1200 / 1300 : identique.

## Done When

- [x] Portes vertes, 249/252 (le commit dit « résultat consigné dans la tinyspec » : le voici)
- [x] `grep -rn "992px" tokens src/styles integrations/odoo/addons docs/16*` vide (docs/03 garde 992 dans l'historique daté)
- [x] Les deux modules identiques au `diff -rq` ; prod mesurée

## Relevé (2026-09-16)

Instance jetable `piqueray-odoo-bp1200` (port 8113, montant CE worktree, vérifié `docker inspect`), seed 23/08 restaurée
(piège du filestore posé à côté du dossier `<db>/` rejoué et corrigé à la main, `-u piqueray_ds` avec `--db_host db`),
mesuré sur la page d'accueil à six largeurs par iframes de largeur fixe, polices chargées :

| Largeur | Burger | Nav | Écart de page | CTA SAV | Ligne basse footer |
|---|---|---|---|---|---|
| 1180 · 1199 | visible | absente | 80 (Tablette) | pleine largeur | 24 |
| 1200 · 1300 · 1650 | absent | **6 entrées sur une ligne** | 128 (Desktop) | **279** (règle « Desktop seul » tenue jusqu'à 1999, bornée à 1599 avant) | 27 |
| 2000 | absent | une ligne, écart 32 | 192 (Wide) | 302 | 24 |

Les 24 règles `min-width: 992px` encore servies viennent toutes du bundle Bootstrap d'Odoo, aucune du module (vérifié
feuille par feuille). Captures 1180 (burger, hero Tablette) et 1200 (nav sur une ligne) prises dans Chrome, non committées.

Restes nommés : `contracts/formulaire.contract.json` décrit encore les paliers « 768 / 992 / 1600 » dans le texte de la prop
`presentation` (recopié dans `Formulaire.tsx` généré) — une description de contrat, donc un bump et ses cinq miroirs Odoo :
hors de ce tiny. Les images de colonne unique (`photo-sav`, `carte-reassurance`, 738 px) restent à retailler pour 1103.

**Reste nommé par l'agent prod** : le commit ne bumpe pas la version du manifeste `piqueray_ds` ; le module a été mis à jour
parce que le commit header `10888cb` la bumpait dans le même déploiement. Un futur patch CSS qui partirait SEUL doit vérifier
qu'Odoo.sh régénère bien le bundle sans bump (ce matin, Wide 2000 est parti seul et le CSS neuf a été servi en 47 s : le
bundle d'assets ne dépend pas de la version du module, mais ce n'est mesuré que deux fois).

## Clôture (owner, 2026-09-16, après déploiement)

- **Images à 738 : accepté tel quel.** L'owner tranche : pas de passe de retaillage pour la colonne Tablette qui monte à 1103 ;
  le rendu actuel convient. Fermé, pas différé.
- **Descriptions de contrat (`formulaire` prop `presentation`, `faq` prop `presentation`) qui citent « 768 / 992 / 1600 » :
  laissées telles quelles, à dessein.** Le `graphDigest` est GLOBAL et sensible au contenu (`scripts/odoo/lib/repo-data.ts`) :
  corriger deux phrases ferait bouger le digest porté par tous les blocs de `components.xml`, `version_guard.js`,
  `scan-saved-versions.ts`, `inputs.lock.json` et la fixture `version-drift`, puis exigerait un redéploiement client pour que
  les pages sauvegardées ne soient pas signalées en dérive. Coût disproportionné pour un texte que rien ne rend. La phrase
  juste est ici et dans `docs/03` ; la corriger dans les contrats se fera au prochain bump RÉEL de chacun. Essai fait puis
  annulé : avec les deux phrases corrigées, `npm run build` et `odoo:module:check` (23/23) passent — les miroirs du digest
  (`inputs:check`, eval `version-drift`) n'ont PAS été lancés, donc leur verdict n'est pas mesuré ; les deux contrats sont
  revenus à l'octet, `git status` propre.
- **Manifeste non bumpé par un patch CSS** : consigné plus haut, rien à faire tant que l'observation tient (deux relevés).
