# Conventions de l'équipe

## Branches
Le dépôt suit un flux GitFlow :
- `main` contient les versions publiées ; `develop` est la branche d’intégration.
- Aucun push direct sur `main` ou `develop`.
- Créer une branche par issue, depuis `develop` : `feature/<numéro>-<sujet>` ou `fix/<sujet>`.
- Les branches `release/<version>` partent de `develop`; les `hotfix/<version>` partent de `main`, puis sont reportées dans `develop`.
- Les versions sont identifiées par des tags annotés SemVer, par exemple `v1.0.0`.

## Messages de commit
Respecter Conventional Commits : `type(portée): description`.

Exemples :
- `feat(notes): moyenne pondérée`
- `fix(classement): ordre alphabétique des ex aequo`
- `test(cli): couvrir l’export JSON`

La portée est en minuscules, sans espace ni accent. Un commit correspond à une modification logique. Les hooks partagés peuvent être activés avec :
```bash
git config core.hooksPath .githooks
```

## Pull requests et revue
- Ouvrir les PR vers `develop` et indiquer `Closes #<numéro>` dans la description.
- Mentionner l’utilisation d’une IA si applicable.
- Avant la revue, exécuter `pytest -q` et `ruff check .`; la CI doit réussir.
- Un membre autre que l’auteur doit approuver la PR.
- Répondre aux remarques en poussant des commits de correction, puis redemander une revue.

## En cas de conflit
Mettre à jour la branche depuis `develop`, résoudre les conflits, puis relancer les tests. Ne jamais pousser de force sur une branche partagée.