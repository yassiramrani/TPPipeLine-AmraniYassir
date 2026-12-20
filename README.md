# TP DevOps : intégration SonarQube

Yassir Amrani · EMSI Tanger · 5DDSIT G1

Le [Jenkinsfile](Jenkinsfile) compile et vérifie le projet Java avec Maven, lance l’analyse statique SonarQube et attend le résultat de la Quality Gate. Le jeton est fourni par Jenkins et n’est pas versionné.

Le build Jenkins du 18 décembre 2026 s’est terminé avec **SUCCESS** et une Quality Gate **PASS**. L’exécution vérifiée porte sur le projet Maven existant : aucun lien vers le projet de départ indiqué dans Classroom n’était disponible au moment du test.

- [Rapport et configuration](RAPPORT_SONARQUBE.md)
- [Résultats de l’analyse](preuves/sonar-mesures.json)

![Résultat du build Jenkins](captures/sonar-01-jenkins.png)

![Mesures SonarQube](captures/sonar-02-api.png)
