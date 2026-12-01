# Livraison Abdedaym — semaine du 30 novembre au 6 décembre

## Tests d'attaque : état initial du 1er décembre

Branche : `test/appointments-security`. Contrat : fichier de tâches fourni par
l'équipe le 30 novembre. Le détail test → menace → résultat attendu est dans
[tests-securite.md](../tests-securite.md).

Les 14 nouveaux cas sont implémentés et compilent avec .NET 10.0.403. Le premier
run local complet donne **33 tests : 19 réussis, 14 échoués, aucun ignoré**.
Les 19 tests existants restent donc verts. Les 14 nouveaux tests ne sont pas
présentés comme une sécurité déjà démontrée : ils constituent la spécification
exécutable des contrôles attendus de Freddy.

| Observation réelle | Attendu par le contrat | Cause à traiter |
|---|---|---|
| `GET /api/appointments` sans token renvoie 404 | 401 | La route n'existe pas encore dans le `main` de départ |
| Lecture/liste/création de rendez-vous avec un token valide renvoie 404 | 200 / 201 | Endpoints rendez-vous absents ; les contrôles positifs échouent avant de conclure sur le BOLA |
| Sixième tentative de login renvoie 401 | 429 | Limiteur `auth` encore absent |

La fabrique fournit une base EF InMemory par test, de vrais utilisateurs Identity
et une IP de test fixe. Les tokens normaux viennent du service de l'API. Les
tokens forgés/expirés et les mots de passe sont générés à l'exécution. Aucun
gestionnaire d'authentification, endpoint factice ou filtre de CI n'a été ajouté.

Commande utilisée, depuis la racine de la branche, avec le SDK temporaire :

```bash
/tmp/clinic-dec-sdk/dotnet/dotnet test api/ClinicBooking.slnx \
  --configuration Release \
  --logger 'trx;LogFileName=appointments-security.trx' \
  --results-directory /tmp/clinic-dec-review/tests
```

Le fichier TRX local est temporaire et n'est pas commité. Le run GitHub de la PR
draft fournira une preuve durable du rouge initial. Après intégration des endpoints,
conserver également le run vert et une capture du tableau des checks.

## Dépendances et revues

- Dependabot : les PR #40–45 sont relues une par une. #40 (Actions) a été validée
  après relance des workflows le 1er décembre et fusionnée en `49a8435`.
  Les PR NuGet sont remises sur le nouveau `main`, puis testées avant leur fusion.
  Leur état final est complété après chaque validation.
- #39 : revue de reprise publiée le 1er décembre. Le head est encore celui du
  correctif Docker de novembre. La séparation `remediation-propose` sans secrets /
  `remediation-open-pr` sans build, désormais demandée à Hajar, n'est pas livrée.
  [Revue demandant cette modification](https://github.com/securestack-team/clinic-booking/pull/39#pullrequestreview-6130169614).
- Freddy : aucune PR `feature/appointments` n'était publiée au démarrage de ce
  travail. La PR de tests reste draft et ne doit pas être mergée tant que les
  fonctionnalités réelles ne satisfont pas le contrat.

## Comment présenter ce travail

« Je traduis les menaces en requêtes d'attaque vérifiables. Deux patients et un
médecin sont créés dans une base de test isolée. Je prouve qu'un utilisateur
autorisé peut agir, puis que l'utilisateur qui attaque ne peut pas lire ou annuler
les données de l'autre. Je vérifie aussi les JWT, les rôles, les données invalides,
les doublons de créneau et la force brute sur le login. »

« Un 404 n'est pas automatiquement une preuve de BOLA : si la route n'existe pas,
elle répond aussi 404. Mes cas positifs et la vérification des données persistées
évitent cette fausse preuve. À ce stade, le rouge signale les fonctionnalités à
livrer ; il ne faut pas désactiver les tests pour le cacher. »

« Les mises à jour Dependabot passent par une revue et des checks avant fusion.
Le bot de remédiation reste une proposition de correction, jamais un merge
automatique. Sa validation finale attend la séparation des permissions demandée
dans le nouveau planning. »

## Conditions pour déclarer la livraison terminée

- [ ] PR des endpoints de Freddy relue, contrat respecté et changements intégrés.
- [ ] Les 14 cas d'attaque et tous les tests existants passent dans la pipeline.
- [ ] Toutes les PR Dependabot #40–45 sont mergées ou fermées avec justification.
- [ ] Nouvelle version de #39 relue selon les deux jobs demandés.
- [ ] Captures / liens des runs rouge et vert conservés, sans token ni secret.
- [ ] PR de tests approuvée par une autre personne et mergée avant le 6 décembre.
