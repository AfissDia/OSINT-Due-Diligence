# SRC-009 - Détection reproductible d'un secret fictif

**Nature :** corpus technique simulé. Aucun secret réel.

Le dossier `f04_public_repo/` simule un ancien dépôt public contenant `config.old`. Le fichier inclut un jeton volontairement fictif.

Commande de reproduction :

```bash
gitleaks detect --source evidence/cyber/f04_public_repo \
  --no-git \
  --config scripts/gitleaks-f04.toml \
  --report-format json \
  --report-path evidence/cyber/f04_gitleaks_report.json
```

`SRC-009_gitleaks_expected_report.json` représente le résultat attendu du jeu de données. Il ne doit pas être présenté comme une sortie réellement exécutée si Gitleaks n'a pas été lancé localement.
