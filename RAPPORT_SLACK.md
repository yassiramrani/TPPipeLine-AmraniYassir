# TP DevOps — Intégration Slack dans Jenkins

**Yassir Amrani · EMSI 5DDSIT**
Branche : **SlackPipeLine-AmraniYassir**

## Objectif

Ajouter une notification de fin au pipeline Java/Maven existant, sans placer de jeton Slack dans Git. Le pipeline récupère le projet, le compile, exécute ses vérifications, construit le JAR et le lance. Le JAR est archivé lorsque la construction réussit.

## Configuration Jenkins et Slack

1. Installer le plugin **Slack Notification** dans Jenkins.
2. Dans un espace Slack de test autorisé, installer l’app Jenkins, puis l’inviter dans le canal de test. Le bot doit disposer de l’autorisation d’écrire dans ce canal.
3. Dans **Manage Jenkins → Credentials**, créer un identifiant de type **Secret text** nommé **tp-slack-bot** et y enregistrer le jeton du bot. Ne jamais le placer dans le README, dans le Jenkinsfile ou dans une capture.
4. Dans **Manage Jenkins → System → Slack**, définir l’espace de travail et le canal par défaut, et activer **Custom Slack app bot user**. Définir aussi l’URL de Jenkins pour que le lien du build soit utilisable.
5. Créer un job **Pipeline script from SCM** sur cette branche, avec **Jenkinsfile** comme chemin du script. Le nœud Linux doit disposer de Git, de Maven et d’un JDK compatible Java 17.
6. Lancer un premier build sans notification, puis cocher **NOTIFY_SLACK** uniquement pour un essai dans le canal convenu.

## Comportement

Le bloc post/always compose un message avec le nom du job, le numéro du build, son état et son lien. Le vert correspond à un succès, le rouge à un échec et l’ambre aux autres états. Le bloc de gestion d’erreur demande le statut **UNSTABLE** si l’envoi échoue ; un échec de compilation n’est pas masqué. Le lien du build renvoie à l’instance Jenkins locale. Le paramètre de notification est désactivé par défaut.

## Résultats vérifiés

- Exécution locale : **BUILD SUCCESS** ; trois vérifications du projet réussies (sans argument, argument vide et argument personnalisé). Le JAR affiche **Bonjour, DevOps !**.
- **Jenkins 2.580.3, build #1 : SUCCESS.** Le 18 décembre 2026 à 18 h 54 UTC, les étapes Checkout, Build, Test et package ont réussi et le JAR a été archivé.
- **Slack : notification réelle reçue.** Le bot *Jenkins TP* a envoyé le statut **SUCCESS** au canal privé **#jenkins-tp**. La capture de Slack confirme la réception du même build #1.
- L’essai valide le scénario de succès. Les scénarios d’échec et de notification désactivée n’ont pas été soumis au canal.

Références : [Plugin Slack Notification](https://plugins.jenkins.io/slack/) et [Étape slackSend](https://www.jenkins.io/doc/pipeline/steps/slack/).

## Captures du test réel

![Figure 1. Journal Jenkins : build #1 terminé en SUCCESS](captures/slack-jenkins-build-01.png)

![Figure 2. Notification du bot Jenkins TP reçue sur Slack](captures/slack-jenkins-message-01.jpg)
