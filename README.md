# NovaTech Defense — Due Diligence OSINT

Projet académique de due diligence réputationnelle et cyber sur une **entreprise fictive**.

## Jour actuel du rendu
Projet finalisé le **14 septembre 2026** après un déroulé en 5 jours.

## Objectif
Évaluer, à partir de sources ouvertes et légales, les risques pouvant influencer une décision d'acquisition : gouvernance, actionnariat, litiges, exposition cyber, conformité apparente et réputation.

## Cible fictive
- Société : NovaTech Defense SAS
- Localisation : Toulouse, France
- Création : 2012
- Effectif : environ 120 salariés
- Secteur : défense, systèmes embarqués et communications sécurisées
- Valorisation de l'opération : 42 M€

## Règles de l'enquête
- aucune intrusion ;
- aucune ingénierie sociale active ;
- collecte passive et légale ;
- outils open source uniquement ;
- résultats reproductibles ;
- données, personnes et documents du scénario fictifs.

## Structure du dépôt
- `docs/` : rapport, méthodologie, scénario et note OPSEC
- `investigation/` : journal d'enquête, sources et findings
- `evidence/` : preuves fictives classées par thème
- `maps/` : cartographie de l'écosystème et des risques
- `scripts/` : éléments techniques reproductibles

## Findings finalisés
| ID | Sujet | Score | Niveau |
|---|---|---:|---|
| F01 | Transparence limitée de l'actionnariat / UBO | 15/25 | Élevé prioritaire |
| F02 | Ancien contentieux fournisseur | 6/25 | Modéré |
| F03 | Ancien environnement de développement référencé | 9/25 | Modéré |
| F04 | Ancien secret exposé dans un dépôt public | 12/25 | Élevé |
| F05 | Comptes salariés présents dans une fuite simulée | 12/25 | Élevé |
| F06 | Domaine de typosquatting | 12/25 | Élevé |
| F07 | Conformité RGPD/NIS2 apparente insuffisamment démontrée | 6/25 | Modéré |
| F08 | Signaux faibles réputationnels | 4/25 | Faible |

## Recommandation finale
**GO CONDITIONNEL** : l'acquisition reste envisageable, mais uniquement après clarification de la chaîne de contrôle, audit des secrets, contrôle des comptes exposés, surveillance du typosquatting et revue RGPD/NIS2.

## Déroulé synthétique
- Jour 1 — cadrage, scénario, méthodologie, OPSEC, structure GitHub et début du rapport.
- Jour 2 — corporate, actionnariat et juridique : F01, F02, F03.
- Jour 3 — exposition cyber : F04, F05, F06.
- Jour 4 — conformité, réputation, scoring et cartographie : F07, F08.
- Jour 5 — corrélation, recommandations, executive summary et préparation de soutenance.

## Licence
MIT pour le code et les scripts du dépôt.

## Avertissement
NovaTech Defense, Asteria Participations, Meridian Strategic Holdings et les personnes mentionnées sont fictives. Le corpus sert uniquement à l'exercice académique.
