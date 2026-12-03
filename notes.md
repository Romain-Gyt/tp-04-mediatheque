## MED-401 - Un rapport de tests lisible
- Ajout d'`allure-junit5` (`2.29.1`) dans `pom.xml` et structuration des 6 classes de tests avec `@Epic`, `@Feature`, `@Story("R1")`…`@Story("R9")` et `@Severity` (`CRITICAL` / `NORMAL`).
- Test instable détecté grâce à l'onglet *Retries* / marque *Status changed after retry* d'Allure après 5 exécutions sans `clean` : `CalculateurPenalitesTest#dix_jours_de_retard_sur_un_livre_coutent_1_40` tirait une `Categorie` au hasard (`new Random()`), échouant 1 fois sur 3 lorsqu'il tombait sur `Categorie.ENFANT` (exonéré de pénalité).
- Correction : remplacement du tirage aléatoire par `Categorie.ADULTE` et suppression de `<rerunFailingTestsCount>2</rerunFailingTestsCount>` dans `pom.xml`.
- Débrief : `rerunFailingTestsCount` masquait à la fois les tests non déterministes et d'éventuelles conditions de concurrence intermittentes dans le code métier en les faisant repasser au vert silencieusement.

## MED-402 - Un his## MED-402 - Un historique entre deux runs
- Publication des résultats Allure depuis `tests-unitaires` (uniquement sur `ubuntu-latest` et avec `!cancelled()`) et déploiement sur GitHub Pages via le job `rapport-allure` à chaque push sur `main`.
- Conservation de l'historique entre les runs par récupération des fichiers `history/*.json` depuis le site GitHub Pages précédent avant `allure generate`.
- URL du rapport publié : <http://127.0.0.1:49765/#>- Débrief : une tendance est plus utile qu'un rapport isolé car elle révèle la trajectoire du projet (dégradation progressive des temps d'exécution, réapparition d'un test instable, baisse du nombre de tests exécutés ou hausse silencieuse des tests ignorés).
- - Débrief : une tendance est plus utile qu'un rapport isolé car elle révèle la trajectoire du projet (dégradation progressive des durées, réapparition d'un test instable ou baisse silencieuse du nombre de tests exécutés).

## MED-403 - Observer l'API avec Prometheus
- Configuration de `monitoring/prometheus.yml` pour collecter les métriques de `mediatheque-api` (`/metrics`) toutes les 5 secondes.
- Requêtes PromQL exécutées pendant le test de charge (`perf/consultation.jmx`, 20 usagers sur 120 s) :
    - Débit : `sum(rate(mediatheque_http_requests_total[1m]))` → `<ta_valeur> req/s`
    - Taux d'erreurs 5xx : `sum(rate(mediatheque_http_requests_total{status=~"5.."}[1m])) or vector(0)` → `0`
    - Latence P95 : `histogram_quantile(0.95, sum by (le) (rate(mediatheque_http_request_duration_seconds_bucket[1m])))` → `<ta_valeur> s`
- Explosion de cardinalité détectée et corrigée :
    - **Avant correction :** l'étiquette `path` enregistrait l'URI brute (`/api/documents/L-00001`, etc.), faisant grimper `count({__name__=~"mediatheque_http_.*"})` jusqu'à **~385 000 séries** (plus de 130 000 dès le premier tir de 2 minutes) et augmentant à chaque nouvelle exécution.
    - **Après correction :** normalisation des routes dans `ServeurApi.java` (`/api/documents/{code}`, `/api/adherents/{numero}/reservations`, `/autre`), stabilisant le nombre de séries à **`<nombre_apres>`** de manière constante d'un run à l'autre.
- Débrief : Prometheus stocke chaque combinaison unique `(nom_métrique, ensemble_de_labels)` comme une série temporelle distincte en mémoire et dans son index TSDB ; placer un identifiant non borné dans une étiquette provoque une explosion de cardinalité qui sature la mémoire et dégrade fortement les temps de requête.