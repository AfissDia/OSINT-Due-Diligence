# Méthodologie OSINT

## Principe général
L'enquête est passive, légale et reproductible. Elle repose uniquement sur des sources ouvertes ou sur un corpus fictif fourni pour le scénario. Aucune intrusion, exploitation de vulnérabilité ou ingénierie sociale active n'est réalisée.

## Chaîne de travail
1. Définir le périmètre.
2. Collecter les informations.
3. Vérifier les sources et les recouper.
4. Qualifier les observations.
5. Documenter un constat uniquement si l’élément présente un impact potentiel.
6. Évaluer probabilité, impact et niveau de confiance.
7. Enregistrer la source, la preuve et l'action dans le dépôt.
8. Alimenter le rapport au fur et à mesure.

## Niveaux de confiance
- **Élevé** : source directe ou plusieurs sources cohérentes.
- **Moyen** : source plausible mais non entièrement corroborée.
- **Faible** : signal isolé ou difficile à confirmer.

## Scoring
Le score est calculé par : `probabilité × impact`.

- 1 à 5 : faible
- 6 à 10 : modéré
- 11 à 15 : élevé
- 16 à 25 : critique

## Reproductibilité
Chaque action significative est inscrite dans `investigation/timeline.csv`. Les sources sont listées dans `investigation/sources.csv`. Les risques sont synthétisés dans `investigation/findings.csv`.

## Exemple F04 - détection Gitleaks
Commande de reproduction locale (non exécutée dans le cadre de cette révision) :

```bash
gitleaks detect --source evidence/cyber/f04_public_repo   --no-git   --config scripts/gitleaks-f04.toml   --report-format json   --report-path evidence/cyber/f04_gitleaks_report.json
```

Le dépôt utilise une règle personnalisée et un secret fictif de démonstration. Aucun secret réel n'est stocké.
