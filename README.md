# Nakama Boond — Plugin Claude Code

Rapport dirigeant ESN depuis BoondManager. Genere des dashboards financiers interactifs avec CA, marge, intercontrat, staffing et pipeline commercial.

## Installation

```bash
claude plugin add /chemin/vers/nakama-boond-plugin
```

Ou depuis un repo Git :
```bash
claude plugin add https://github.com/nakama-esn/boond-report-plugin
```

A l'installation, Claude Code demandera 3 identifiants BoondManager :
- **Client Token** — dans Administration > Dashboard
- **Client Key** — dans Administration > Dashboard
- **User Token** — dans Parametres > Securite

Ces identifiants sont stockes de maniere securisee dans le keychain du systeme.

## Usage

```
/nakama-boond:rapport-dirigeant 2026-01-01 2026-03-31
```

Genere un rapport complet avec :
- KPIs financiers (CA, marge, rentabilite)
- Split internes vs freelances
- Intercontrat (personnes, couts, taux de staffing)
- Graphiques interactifs Chart.js
- Alertes (missions faible rentabilite, fins de mission)
- Pipeline commercial

Le rapport est genere en HTML interactif et ouvert dans le navigateur.

## Prerequis

- Claude Code installe
- Un compte BoondManager avec acces API
- Droits suffisants pour consulter les livraisons, factures, ressources et opportunites
