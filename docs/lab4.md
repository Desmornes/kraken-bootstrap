# Lab 4 — Qualité et promotion DEV/PROD

## Étape 0 — Installation J4

- Commit Kraken : f0807d0.
- Workflow réutilisable et render_dag.py mis à jour.
- Airflow et git-sync démarrés avec le projet lab4.

## Étape 1 — Porte qualité

- Pull Request : #8.
- Ruff : All checks passed.
- Tests qualité : 3 passed, 3 skipped, 5 deselected.
- Suite complète : 8 passed, 3 skipped.
- Couverture du code : 84 %.
- Contrôle des valeurs nulles et des identifiants uniques.
- Test avec données invalides : 1 failed, 2 passed,
  3 skipped, 5 deselected.

## Étape 2 — Blocage d'une PR invalide

- Branche : doublon.
- Identifiant de Bastide modifié de 6 à 5.
- Test station_id_is_unique en échec.
- Merge bloqué par les checks obligatoires.
- Build et déploiement non exécutés.
- Artefact test-report téléchargé.
- Rapports JUnit et couverture générés.

## Étape 3 — Protection PROD

- Environnement GitHub : prod.
- Reviewer configuré : RYANETCHUIESSE.
- Prevent self-review activé.
- Contournement administrateur désactivé.
- Déploiement limité à main.
- Clé SSH B distincte de la clé DEV.
- Secret PROD : KRAKEN_PROD_DEPLOY_KEY.

## Étape 4 — Déploiement DEV/PROD

- Pull Request : #10.
- Exécution GitHub Actions : #24.
- Commit source :
  064cedf9236c4411c18bd3b7844e03a2aa76128b
- Déploiement DEV : succès.
- Déploiement PROD après approbation : succès.
- Commit deployments DEV : 84fcf4d.
- Commit deployments PROD : 9909177.
- DAG DEV : kraken-bootstrap-dev.
- DAG PROD : kraken-bootstrap-prod.
- Schedule initial : 0 6 * * *
- Exécution Airflow DEV : succès.
- Sortie : output/stations.parquet.
- Durée : 3 min 01 s.

## Étape 5 — Traçabilité de l'image

Commit source :
064cedf9236c4411c18bd3b7844e03a2aa76128b

Digest GHCR, DEV et PROD identiques :

sha256:c705ac52d3862eff83f79d028116a7dea85f3cffbfa52d3fc2a2d8b4e4bf9763

La même image est promue de DEV vers PROD sans
reconstruction lors de la promotion.

Les deux DAGs sont visibles dans Airflow.

## Étape 6 — Rollback

### Modification du schedule

- Branche : changement-schedule.
- Pull Request : #11.
- Commit de modification :
  fabb8a6380e49d1da91a481783b3baec0e958313
- Commit de merge :
  f2d1e42e0d255e2c9c4a8a6ceab0bf24b70698f6
- Exécution GitHub Actions : #26.
- Ancien schedule : 0 6 * * *
- Nouveau schedule : 0 8 * * *
- Déploiement DEV : succès.
- PROD bloqué en attente d'approbation.
- Déploiement PROD après approbation : succès.
- Schedule DEV et PROD vérifié : 0 8 * * *

Digest DEV et PROD :

sha256:59332219f91bb5a8f443037c3912192ccedb86626109fee4485193893c5d9424

### Annulation du changement

- Branche : rollback-schedule.
- Pull Request : #12.
- Commande utilisée :
  git revert --no-edit fabb8a6380e49d1da91a481783b3baec0e958313
- Commit de revert : b70d3db.
- Commit de merge :
  451e9b50f2be832f985ab40fa7293d9116bc14d6
- Exécution GitHub Actions : #28.
- Déploiement DEV : succès.
- PROD bloqué en attente d'approbation.
- Configuration DEV et PROD restaurée dans deployments.
- Commit deployments final : e859d6c.

### Vérification finale

- Schedule DEV : 0 6 * * *
- Schedule PROD : 0 6 * * *
- Commit source DEV et PROD identique :
  451e9b50f2be832f985ab40fa7293d9116bc14d6

Digest DEV et PROD identique :

sha256:db12e5fe597e506880efbe5c573ecdf7019a78b05feb2ebd4affc7548f251ab5

Le rollback est réalisé par git revert dans le dépôt
source, suivi d'une Pull Request et du pipeline CI/CD.

Aucune modification manuelle des DAGs dans deployments.

## Incident technique — Git-sync

### Symptôme

Le DAG PROD était présent dans deployments mais absent
de l'interface Airflow.

### Cause identifiée

Git-sync s'est arrêté avec un code de sortie 1 après
une erreur DNS :

Could not resolve host: github.com

### Résolution

Relance du service git-sync :

docker compose -p lab4 -f docker-compose.gitsync.yml up -d git-sync

Les deux fichiers DAG ont ensuite été synchronisés.

Un redémarrage du service Airflow a permis de retrouver
les deux DAGs dans l'interface :

docker compose -p lab4 -f docker-compose.gitsync.yml restart airflow

Aucun volume n'a été supprimé.

## Conclusion

- Porte qualité opérationnelle.
- PR contenant des données invalides bloquée.
- Promotion DEV/PROD avec approbation humaine.
- Traçabilité des images par digest SHA256.
- Rollback automatisé via Git et CI/CD.
- Configuration initiale restaurée dans deployments.

