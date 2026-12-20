# TP DevOps : intégration SonarQube dans Jenkins

**Yassir Amrani, EMSI 5DDSIT**

Branche : **SonarQubePipeLine-AmraniYassir**

## Objectif et périmètre

Intégrer l’analyse statique à Jenkins. Le test porte sur le projet Java/Maven existant TPPipeLine-AmraniYassir. L’énoncé mentionne un projet d’exercice présentant des vulnérabilités intentionnelles, mais aucun fichier ni lien vers ce projet n’a été trouvé dans la fiche Classroom. Les mesures ci-dessous ne portent que sur le projet Maven existant.

## Mise en place

SonarQube 9.9.8.100196 fonctionne dans un conteneur Docker de laboratoire avec une base H2 intégrée et un projet privé. Le contrôleur de test utilise un agent Linux avec Git, Maven et un JDK compatible Java 17. Définir SONAR_HOST_URL côté agent et enregistrer le jeton limité au projet comme **Secret text** sous l’identifiant tp-sonar-analysis dans Jenkins. Aucun jeton ne figure dans Git.

Le pipeline récupère la branche, compile et exécute les vérifications Maven, puis lance SonarScanner for Maven. Le scanner attend les résultats de la Quality Gate ; une gate en échec ou une analyse incomplète fait échouer l’étape.

## Résultats mesurés

Le build Jenkins **#1** du 18 décembre 2026 se termine avec le statut **SUCCESS**. La Quality Gate indique **PASS**.

| Indicateur | Valeur |
|---|---:|
| Lignes de code | 59 |
| Bugs | 0 |
| Vulnérabilités | 0 |
| Points de sécurité à examiner | 0 |
| Alertes de maintenabilité | 1 |
| Couverture rapportée | 0.0 % |

- **java:S106** (CODE_SMELL) : Replace this use of System.out or System.err by a logger.

Une absence d’alertes n’atteste pas de l’absence de vulnérabilités. La valeur de couverture ne remplace pas un rapport JaCoCo ou équivalent : les trois vérifications fonctionnelles Maven ne mesurent pas la couverture.

## Captures du test

![Exécution réelle du build Jenkins](captures/sonar-01-jenkins.png)

![Résultats réels relevés par l’API SonarQube](captures/sonar-02-api.png)

Source : [SonarScanner for Maven](https://docs.sonarsource.com/sonarqube-community-build/analyzing-source-code/scanners/sonarscanner-for-maven).
