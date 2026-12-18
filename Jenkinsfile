pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
    }

    parameters {
        booleanParam(name: 'NOTIFY_SLACK', defaultValue: false,
                     description: 'Activer uniquement après configuration du canal de test dans Jenkins.')
    }

    stages {
        stage('Checkout') {
            steps {
                deleteDir()
                checkout scm
                sh 'git log -1 --format="%h %s"'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }
        stage('Test, package et exécution') {
            steps {
                sh 'mvn -B package'
                sh 'java -jar target/tp-pipeline.jar'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'target/tp-pipeline.jar', fingerprint: true
        }
        always {
            script {
                def result = currentBuild.currentResult
                def color = result == 'SUCCESS' ? 'good' : (result == 'FAILURE' ? 'danger' : 'warning')
                if (params.NOTIFY_SLACK) {
                    catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', catchInterruptions: false) {
                        slackSend tokenCredentialId: 'tp-slack-bot',
                                  botUser: true,
                                  color: color,
                                  failOnError: true,
                                  message: "Jenkins : ${env.JOB_NAME} #${env.BUILD_NUMBER} — ${result} (<${env.BUILD_URL}|Détails>)"
                    }
                } else {
                    echo "Notification Slack désactivée pour cette exécution (${result})."
                }
            }
        }
    }
}
