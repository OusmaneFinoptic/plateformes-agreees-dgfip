# Plateformes Agréées (PA / ex-PDP) — liste DGFiP, mise à jour quotidienne

Jeu de données **ouvert et à jour** des plateformes de dématérialisation immatriculées par la DGFiP pour la **facturation électronique obligatoire** en France (réforme du 1er septembre 2026).

- 📄 **[`data/plateformes.csv`](data/plateformes.csv)** — les 137 plateformes : nom, éditeur, SIREN, statut d'immatriculation, site, profils cibles, notes
- 🔄 **Synchronisé chaque jour** avec la [liste officielle DGFiP](https://www.impots.gouv.fr/liste-des-plateformes-de-dematerialisation-partenaires-pdp-immatriculees-sous-reserve) (GitHub Action quotidienne)
- 🕐 Historique des immatriculations/retraits : voir l'historique git de `data/plateformes.csv`

## Contexte

Au **1er septembre 2026**, toutes les entreprises françaises assujetties à la TVA doivent pouvoir **recevoir** des factures électroniques via une Plateforme Agréée (les grandes entreprises et ETI doivent aussi **émettre**). Les PME/TPE émettront à partir du 1er septembre 2027. « Plateforme Agréée (PA) » est le nom officiel, depuis juillet 2025, des ex-« Plateformes de Dématérialisation Partenaires (PDP) ». Le Portail Public de Facturation (PPF) n'assure plus l'échange des factures : passer par une PA est obligatoire.

## Outils construits sur ce dataset

- **[Comparateur des 137 PA](https://conforme2026.fr/comparateur)** — filtrable par profil (auto-entrepreneur, TPE, PME), critères publics
- **[Simulateur de conformité](https://conforme2026.fr/simulateur)** — diagnostic gratuit en 5 questions
- **[Guides par métier](https://conforme2026.fr/metiers/auto-entrepreneur)** — auto-entrepreneur, avocat, artisan BTP, consultant…

Maintenu par [conforme2026.fr](https://conforme2026.fr), guide indépendant de la réforme (aucun éditeur de logiciel ne détient ce site).

## Format

CSV, séparateur `;`, encodage UTF-8 (BOM) :

| Colonne | Description |
|---|---|
| `nom` | Nom de la plateforme tel qu'immatriculé |
| `editeur` | Société éditrice (si distincte) |
| `siren` | SIREN de l'éditeur |
| `statut` | `immatriculee` ou `immatriculee_sous_reserve` (rapport d'audit attendu) |
| `site` | Site officiel |
| `cibles` | Profils/secteurs cibles revendiqués, séparés par `\|` |
| `notes` | Précisions (audit, périmètre…) |

## Licence

Données source : DGFiP, [Licence Ouverte / Open Licence v2.0 (Etalab)](https://www.etalab.gouv.fr/licence-ouverte-open-licence/). Enrichissements (cibles, notes) : même licence — réutilisation libre avec mention de la source.
