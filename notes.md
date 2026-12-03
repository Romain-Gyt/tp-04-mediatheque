## MED-401 - Un rapport de tests lisible
- Ajout d'`allure-junit5` (`2.29.1`) dans `pom.xml` et structuration des 6 classes de tests avec `@Epic`, `@Feature`, `@Story("R1")`…`@Story("R9")` et `@Severity` (`CRITICAL` / `NORMAL`).
- Test instable détecté grâce à l'onglet *Retries* / marque *Status changed after retry* d'Allure après 5 exécutions sans `clean` : `CalculateurPenalitesTest#dix_jours_de_retard_sur_un_livre_coutent_1_40` tirait une `Categorie` au hasard (`new Random()`), échouant 1 fois sur 3 lorsqu'il tombait sur `Categorie.ENFANT` (exonéré de pénalité).
- Correction : remplacement du tirage aléatoire par `Categorie.ADULTE` et suppression de `<rerunFailingTestsCount>2</rerunFailingTestsCount>` dans `pom.xml`.
- Débrief : `rerunFailingTestsCount` masquait à la fois les tests non déterministes et d'éventuelles conditions de concurrence intermittentes dans le code métier en les faisant repasser au vert silencieusement.

## MED-402 - Un historique entre deux runs
- Publication des résultats Allure depuis `tests-unitaires` (uniquement sur `ubuntu-latest` pour éviter les doublons de matrice, avec `!cancelled()` pour conserver les échecs) et déploiement du rapport sur GitHub Pages via le job `rapport-allure` à chaque push sur `main`.
- Conservation de l'historique entre les runs : récupération des fichiers JSON du dossier `history/` depuis le site GitHub Pages précédent dans `allure-results/history/` avant l'exécution de `allure generate` (avec repli silencieux au premier déploiement), permettant d'obtenir les 3 points sur le graphique *Trend*.
- URL du rapport publié : https://<ton-pseudo>.github.io/<ton-depot>/
- Débrief : une tendance est plus utile qu'un rapport isolé car elle révèle la trajectoire du projet (dégradation progressive des temps d'exécution, réapparition d'un test instable, baisse du nombre de tests exécutés ou hausse silencieuse des tests ignorés).

## MED-403