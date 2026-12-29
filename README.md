# Enquête OSINT et due diligence d’acquisition

Projet académique réalisé sur cinq jours, finalisé le 14 septembre 2026. L’étude porte sur NovaTech Defense SAS, une entreprise fictive du secteur de la défense, dans le cadre d’une acquisition estimée à 42 M€.

## Objectif

Évaluer les risques liés à la gouvernance, à l’actionnariat, aux contentieux, à l’exposition cyber, à la conformité et à la réputation avant une décision d’acquisition.

## Méthode

L’analyse repose sur un corpus simulé de 14 sources, leur recoupement, la qualification du niveau de confiance et une cotation des risques (probabilité × impact). Les observations et leurs références sont consignées dans un journal d’enquête. Aucune intrusion ni interaction active avec une cible réelle n’a été réalisée.

## Résultats

| ID | Constat | Score | Niveau |
|---|---|---:|---|
| F01 | Transparence limitée de l’actionnariat | 15/25 | Élevé prioritaire |
| F02 | Ancien contentieux fournisseur | 6/25 | Modéré |
| F03 | Ancien environnement de développement référencé | 9/25 | Modéré |
| F04 | Ancien secret exposé dans un dépôt simulé | 12/25 | Élevé |
| F05 | Comptes professionnels dans une fuite simulée | 12/25 | Élevé |
| F06 | Domaine de typosquatting | 12/25 | Élevé |
| F07 | Conformité RGPD/NIS2 insuffisamment démontrée | 6/25 | Modéré |
| F08 | Signaux faibles réputationnels | 4/25 | Faible |

**Recommandation : GO CONDITIONNEL.** L’acquisition reste envisageable après clarification de la chaîne de contrôle, revue des secrets et comptes exposés, vérification des anciens environnements, surveillance des domaines similaires et revue RGPD/NIS2.

## Cartographie de l’écosystème

![Cartographie des constats et liens capitalistiques](maps/ecosystem.svg)

## Documentation

| Document | Contenu |
|---|---|
| [Rapport d’enquête](docs/report.md) | Analyse détaillée et recommandations |
| [Scénario](docs/scenario.md) | Périmètre fictif |
| [Méthodologie](docs/methodology.md) | Collecte, confiance et cotation |
| [Note OPSEC](docs/opsec.md) | Précautions et limites |
| [Registre des sources](investigation/sources.csv) | 14 références documentées |
| [Registre des constats](investigation/findings.csv) | 8 risques et recommandations |
| [Journal d’enquête](investigation/timeline.csv) | Chronologie des travaux |
| [Preuves](evidence/) | Corpus simulé classé par thème |
| [Démonstration Gitleaks](evidence/cyber/SRC-009_gitleaks_note.md) | Procédure locale et résultat attendu |

## Outils et limites

OSINT, Gitleaks (règle de démonstration), Graphviz, Git et CSV. Le résultat Gitleaks fourni est un résultat attendu, pas une preuve d’exécution. Le corpus ne permet pas de confirmer une compromission ni de conclure à une non-conformité interne.

Les entreprises, personnes, domaines et documents du scénario sont fictifs. Licence MIT pour le code et les scripts.
