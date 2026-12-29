# Due Diligence OSINT - NovaTech Defense

## 1. Synthèse décisionnelle
NovaTech Defense SAS est une PME fictive de 120 salariés, basée à Toulouse et active dans les systèmes électroniques et logiciels destinés au secteur de la défense. Une acquisition estimée à 42 M€ est envisagée.

L'enquête OSINT menée sur 5 jours a identifié huit points de vigilance : un risque prioritaire sur la transparence de l'actionnariat, plusieurs risques cyber élevés, un ancien contentieux fournisseur, une conformité apparente à approfondir et quelques signaux faibles réputationnels.

La recommandation finale est **GO CONDITIONNEL**. L'acquisition reste envisageable, mais elle doit être conditionnée à des vérifications complémentaires sur la chaîne de contrôle, la gestion des secrets, les comptes exposés, le typosquatting et la conformité RGPD/NIS2.

## 2. Contexte et objectif
NovaTech Defense est une PME française fictive de 120 salariés, basée à Toulouse et active dans les systèmes embarqués, communications sécurisées et solutions logicielles pour le secteur de la défense.

L'objectif est d'évaluer les risques publics susceptibles d'influencer la décision d'acquisition : gouvernance, actionnariat, contentieux, exposition cyber, conformité apparente et réputation.

## 3. Périmètre
L'analyse couvre :
- la société et ses dirigeants ;
- l'actionnariat et les liens capitalistiques ;
- les litiges et contentieux ;
- l'exposition cyber visible ;
- la conformité apparente RGPD / NIS2 ;
- la réputation et les signaux faibles.

## 4. Méthodologie
L'enquête repose sur une collecte passive, légale et documentée. Chaque résultat est enregistré dans le journal d'enquête et rattaché à une source. Les informations sont classées selon leur niveau de confiance et les risques sont priorisés selon une matrice probabilité × impact.

Aucune intrusion, exploitation de vulnérabilité ou ingénierie sociale active n'est réalisée.

## 5. Profil de NovaTech Defense
NovaTech Defense SAS a été créée en 2012 à Toulouse. Son activité fictive porte sur les systèmes embarqués, les communications sécurisées et l'intégration de solutions électroniques et logicielles pour le secteur défense.

Direction fictive : Claire Varenne (Présidente), Marc Delcourt (CTO), Nadia Ferel (CFO) et Thomas Reynaud (RSSI).

## 6. Gouvernance et actionnariat
### 6.1 Structure déclarée
Le capital est réparti entre Claire Varenne (32 %), Marc Delcourt (15 %), Asteria Participations SAS (28 %), HexaGrowth (17 %) et le management / salariés (8 %).

Le corpus est examiné pour chaque actionnaire avant approfondissement.

| Actionnaire | Participation | Résultat de l’examen | Suite |
|---|---:|---|---|
| Claire Varenne | 32 % | Aucun signal défavorable dans le corpus | Vérifications standard |
| Marc Delcourt | 15 % | Aucun signal défavorable dans le corpus | Vérifications standard |
| Asteria Participations SAS | 28 % | Société détenue majoritairement par une holding étrangère | Analyse approfondie - F01 |
| HexaGrowth | 17 % | Aucun signal défavorable dans le corpus | Vérifications standard |
| Management / salariés | 8 % | Participation dispersée | Vérifications standard |

### 6.2 F01 - Transparence limitée sur Asteria Participations
Asteria Participations SAS détient 28 % de NovaTech Defense. Le corpus indique qu'Asteria est détenue à 65 % par Meridian Strategic Holdings S.à r.l., société fictive enregistrée au Luxembourg. Le bénéficiaire effectif final de Meridian n'est pas clairement établi.

Cette situation ne démontre pas une irrégularité, mais constitue un point de vigilance important pour une entreprise du secteur défense.

**Évaluation :** probabilité 3/5, impact 5/5, score 15/25 - élevé prioritaire.

**Recommandation :** obtenir l'organigramme capitalistique certifié et les justificatifs UBO avant l'opération.

## 7. Risques juridiques
### F02 - Ancien contentieux fournisseur
Un différend commercial fictif a opposé NovaTech Defense à AeroLink Components entre 2023 et 2024. Le dossier est indiqué comme clôturé par accord transactionnel, mais les modalités précises ne sont pas disponibles.

**Évaluation :** probabilité 2/5, impact 3/5, score 6/25 - modéré.

**Recommandation :** demander la transaction et confirmer l'absence de procédure ou obligation résiduelle.

## 8. Exposition cyber
### F03 - Ancien environnement de développement référencé publiquement
Le sous-domaine `dev.novatech-defense.test` apparaît dans l'historique de certificats et dans une archive web simulée, mais il n'apparaît plus dans l'inventaire DNS actuel.

**Évaluation :** probabilité 3/5, impact 3/5, score 9/25 - modéré.

**Recommandation :** confirmer le retrait complet et vérifier les résidus DNS/certificats.

### F04 - Ancien secret exposé dans un dépôt public
Un dépôt fictif contient un fichier `config.old` avec une clé API de démonstration. Une règle Gitleaks dédiée permet de reproduire la détection localement. Une note indique que la clé a été révoquée en 2025.

**Évaluation :** probabilité 3/5, impact 4/5, score 12/25 - élevé.

**Recommandation :** auditer les dépôts, confirmer la rotation des secrets et mettre en place un contrôle automatique avant publication.

### F05 - Comptes salariés présents dans une fuite simulée
Trois adresses professionnelles apparaissent dans une fuite liée à un service tiers. Aucun mot de passe n'est collecté ni utilisé.

**Évaluation :** probabilité 3/5, impact 4/5, score 12/25 - élevé.

**Recommandation :** vérifier la réutilisation d'identifiants, généraliser le MFA et surveiller les comptes exposés.

### F06 - Domaine de typosquatting
Le domaine `novatech-defence.test` ressemble fortement au domaine officiel `novatech-defense.test`. Aucune campagne active n'est démontrée.

**Évaluation :** probabilité 4/5, impact 3/5, score 12/25 - élevé.

**Recommandation :** mettre en place une surveillance des domaines similaires, des enregistrements défensifs et des politiques SPF/DKIM/DMARC.

## 9. Conformité apparente
### F07 - Conformité RGPD/NIS2 insuffisamment démontrée
Les informations publiques disponibles sur la confidentialité sont incomplètes ou datées. L'OSINT ne permet pas d'établir la conformité interne complète.

**Évaluation :** probabilité 2/5, impact 3/5, score 6/25 - modéré.

**Recommandation :** réaliser une revue documentaire RGPD/NIS2 avant acquisition.

## 10. Réputation et signaux faibles
### F08 - Signaux faibles réputationnels
Quelques commentaires publics isolés mentionnent rotation du personnel, charge de travail et tensions liées aux délais. Les sources sont peu nombreuses et difficiles à corroborer.

**Évaluation :** probabilité 2/5, impact 2/5, score 4/25 - faible.

**Recommandation :** compléter par des entretiens RH et une revue des indicateurs internes.

## 11. Cartographie des risques
| ID | Finding | Score | Niveau |
|---|---|---:|---|
| F01 | Transparence de l'actionnariat / UBO | 15/25 | Élevé prioritaire |
| F02 | Ancien contentieux fournisseur | 6/25 | Modéré |
| F03 | Ancien environnement de développement | 9/25 | Modéré |
| F04 | Secret ancien exposé dans Git | 12/25 | Élevé |
| F05 | Comptes salariés présents dans une fuite | 12/25 | Élevé |
| F06 | Domaine de typosquatting | 12/25 | Élevé |
| F07 | Conformité RGPD/NIS2 apparente | 6/25 | Modéré |
| F08 | Signaux réputationnels faibles | 4/25 | Faible |

## 12. Recommandations principales
1. Clarifier le bénéficiaire effectif d'Asteria Participations.
2. Auditer les dépôts Git et confirmer la rotation de tous les secrets exposés.
3. Contrôler les comptes professionnels présents dans des fuites et généraliser le MFA.
4. Vérifier la disparition complète des anciens environnements de développement.
5. Mettre en place une surveillance des domaines ressemblant à NovaTech.
6. Réaliser une revue documentaire RGPD/NIS2 plus approfondie.

## 13. Conclusion - GO / NO-GO / GO conditionnel
La recommandation finale est **GO CONDITIONNEL**.

Aucun élément du corpus ne justifie à lui seul un NO-GO immédiat : aucune fraude majeure, sanction grave, compromission active ou contentieux critique n'est démontré. En revanche, plusieurs risques élevés imposent des conditions préalables à l'acquisition.

L'opération peut donc être poursuivie uniquement si les vérifications de gouvernance, cyber et conformité sont réalisées avant la finalisation.
