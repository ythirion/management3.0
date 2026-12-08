# Introduction au Management 3.0

[![Licence : CC BY-SA 4.0](https://img.shields.io/badge/Licence-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.fr)

![Slide de couverture de l'atelier Management 3.0](docs/cover.png)

Atelier d'une demi-journée, sans prérequis. Un état d'esprit, des outils et des pratiques pour atteindre les objectifs de l'organisation en gardant le bonheur des personnes comme priorité.
On alterne de courts apports et des expérimentations : Personal Maps, Moving Motivators, Delegation Poker, Dixit Problem Solving, Celebration Grid…

## Déroulé (environ 3h45, pause comprise)

| # | Séquence | Durée |
|---|----------|-------|
| 00 | Ouverture : description, déroulé, règles du jeu | 5' |
| 01 | Qui êtes-vous ? Personal Maps | 15' |
| 02 | D'où vient le management ? 1.0, 2.0, 3.0, Martie | 10' |
| 03 | Motiver les personnes : théories X et Y, intrinsèque / extrinsèque, Moving Motivators | 45' |
| 04 | Responsabiliser les équipes : VUCA, 7 niveaux de délégation, Delegation Poker | 30' |
| – | Pause | 10' |
| 05 | Décider ensemble : Dixit, consentement, consentement systémique, patterns de décision | 45' |
| 06 | Aligner les contraintes : le pourquoi, Culture is everything, OKRs | 15' |
| 07 | Développer les compétences : matrice de compétences, Dreyfus | 15' |
| 08 | Améliorer le tout : Celebration Grid, rétrospective, Leadership is language | 15' |
| 09 | Clôture : Feedforward, échelle, feedback, ressources | 20' |

Matériel : post-its, feutres, feuilles A4, un jeu Delegation Poker par table, un jeu de cartes Dixit.

## Lancer les slides

Les slides sont construites avec [Slidev](https://sli.dev).

```bash
npm install
npm run dev      # présentation en local (http://localhost:3030)
npm run build    # build statique dans dist/
npm run export   # export PDF (intro-management-3-0.pdf)
```

## Déploiement

Le workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) construit les slides et les publie sur GitHub Pages à chaque push sur `main` (ou à la main via *Run workflow*).
Une seule fois, dans le repo GitHub : **Settings → Pages → Source : GitHub Actions**.
Les slides sont servies sous `https://<compte>.github.io/<nom-du-repo>/`.

## Structure

```
slides.md            # point d'entrée et slide de couverture
slides/              # une séquence par fichier (00-ouverture → 09-cloture)
components/          # composants Vue (Timer, Pdf, Video)
theme/               # thème Slidev Signal (repris de l'atelier facilitation) + styles/m3.css
public/              # images extraites des supports d'origine
public/infographies/ # infographies de livres (PDF + aperçu), liées depuis les parties 06, 08 et 09
docs/                # capture de la couverture pour le README
book-infographics/   # sources des infographies
```

Les supports d'origine (`intro-M3.pptx`, `decision-taking.pptx`) restent à la racine comme sources.

## Auteur

Yoan Thirion

## Licence

Ce support est sous licence [Creative Commons Attribution - Partage dans les mêmes conditions 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.fr). Texte complet dans [LICENSE](LICENSE).
Les pratiques présentées sont issues de [Management 3.0](https://management30.com/) (Jurgen Appelo) et de [Decision-Making Principles & Practices](https://leanpub.com/decision-making-principles) (Jimmy Janlén).
