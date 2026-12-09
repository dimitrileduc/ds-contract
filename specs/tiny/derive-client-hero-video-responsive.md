# TinySpec: Rapport de dérive — la vidéo de « Piqueray · Hero vidéo » devient responsive (client, 09/12/2026)

**Branch**: `main` (document seul, aucun code ni JSON touché ici)
**Date**: 2026-12-09
**Status**: en prod chez le client depuis le 09/12/2026 (`psbe-piqueray_srl`, module `19.0.1.34.0` : PR #15 fusionnée 10:06, `c84549a` ; rotation : PR #16 fusionnée 10:39, `9bd90fa`). Tinyspec client : `specs/tiny/hero-video-responsive.md`. Le rapatriement du code ici reste à faire
**Complexity**: small

## What

Arthur (Piqueray) a demandé le 26/11 une version 9:16 de la vidéo d'accueil pour le téléphone ; Produweb l'a livrée le
30/11 avec des encodages AV1. Le client sert désormais la verticale au téléphone tenu droit et l'horizontale ailleurs,
et rechoisit le fichier quand on tourne l'écran.

Le code est écrit dans le dépôt client (`src/piqueray_ds/`), pas ici : l'addon d'ici est en `19.0.1.20.0`, celui du
client en `19.0.1.34.0` ; régénérer depuis ce dépôt rendrait au client deux sources sans `media` et l'ancien H.264,
supprimé chez lui. Ce fichier nomme l'écart pour que la prochaine resynchronisation ne l'efface pas sans le savoir.

## L'écart

| | Ici (`19.0.1.20.0`) | Client (`19.0.1.34.0`) |
|---|---|---|
| Sources de `video.hero-video__Background` | 2 : HEVC, H.264 `avc1.4D4029` | 5, dans cet ordre : paysage AV1 `av01.0.08M.08`, HEVC (inchangé), paysage H.264 — les trois avec `media="(orientation: landscape)"` — puis portrait AV1 `av01.0.05M.08`, portrait H.264, sans condition |
| Fichiers de `static/src/video/` | `hero-video.hevc.mp4`, `hero-video.h264.mp4` | `hero-video.hevc.mp4` (même fichier), `hero-video.paysage.av1.mp4`, `hero-video.paysage.h264.mp4`, `hero-video.portrait.av1.mp4`, `hero-video.portrait.h264.mp4` ; l'ancien H.264 est retiré |
| `hero_video_interaction.js` (`ODOO-036-HERO-VIDEO-INTERACTION`) | refus « mouvement réduit » seul | en plus : `rechoisirLeFilm`, écoute des conditions `media` des sources ; quand le fichier attendu change, `load()` relance le choix natif et le film reprend au même instant |

Raisons d'ordre, mesurées chez le client : un navigateur qui ignore `media` (Chrome et Firefox avant 120) prend la
paysage, comme avant ; Safari sans AV1 (Mac avant M3, iPhone avant 15 Pro) garde le HEVC en paysage (VMAF 95,3 contre
89,0 pour le H.264). Les cinq fichiers durent 42,44 s, ce qui permet la reprise au même instant.

Mesures prod (Lighthouse, MCP chrome-devtools) : démarrage de la vidéo sur mobile 11,2 s → 6,3 s (fichier 6,3 → 2,3 Mo) ;
ordinateur inchangé (1,6 s) ; LCP inchangé (photo d'attente) ; recette guidée sur iPhone conforme, ≈ 3 s pour basculer
à la rotation.

## Ce qui est à inscrire ici au rapatriement

- `integrations/odoo/config/adaptation-registry.json` : l'entrée `ODOO-036-HERO-VIDEO-INTERACTION` couvre désormais
  aussi le choix du fichier à la rotation ; `reasonCode` `odoo-motion-policy` ne le dit plus — à compléter ou à scinder.
- `views/components.xml` : les cinq sources et leur ordre ; les quatre fichiers vidéo.

## Fichiers du client à rapatrier

| Fichier (`src/piqueray_ds/`) | Changement |
|---|---|
| `__manifest__.py` | version `19.0.1.34.0` |
| `views/components.xml` | `s_pqr_hero_video` : cinq sources, commentaire de décision |
| `static/src/video/` | quatre fichiers ajoutés, `hero-video.h264.mp4` retiré |
| `static/src/js/hero_video_interaction.js` | `sourceAttendue`, `rechoisirLeFilm`, écoute des `media` dans `start()` / `destroy()` |
| `migrations/19.0.1.34.0/` | réécriture des sources dans les pages déjà publiées, y compris la forme imbriquée qu'écrit l'éditeur d'Odoo (aucun équivalent ici : propre au client) |
| `tests/test_hero_video.py` | ordre et conditions des sources, fichiers présents, migration (deux formes, rejouée sans effet) |

## Ce qui est à trancher à la source (Figma / contrats)

- `ds.hero-video` : la part `Background` porte un seul `src: {videoUrl}`. Le client sert une liste de sources
  conditionnées par l'orientation. Soit le contrat garde la vidéo comme asset gouverné de l'addon (sa description 2.2.0
  le dit déjà) et la liste reste un fait d'addon, soit la prop devient une liste de sources avec `media` et `type`.
- Photo d'attente : une seule, paysage ; pas de version verticale (hors périmètre côté client).

## Done When

- [x] Ce rapport
- [x] Client : en prod (09/12/2026)
- [ ] Ici : sources, fichiers et script rapatriés, registre à jour, `npm run odoo:derivation:check` vert
- [ ] Contrat `ds.hero-video` tranché
