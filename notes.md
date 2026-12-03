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

## MED-403