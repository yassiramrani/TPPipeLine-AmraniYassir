pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                deleteDir()
                checkout scm
            }
        }
        stage('Compiler et tester') {
            steps {
                sh 'mvn -B -ntp clean verify'
            }
        }
        stage('Analyse SonarQube et Quality Gate') {
            steps {
                withCredentials([string(credentialsId: 'tp-sonar-analysis', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        set +x
                        test -n "$SONAR_HOST_URL" || { echo "SONAR_HOST_URL doit être défini sur l’agent."; exit 2; }
                        mvn -B -ntp org.sonarsource.scanner.maven:sonar-maven-plugin:5.5.0.6356:sonar \
                            -Dsonar.projectKey=emsi-sonarqube-tp-amrani \
                            -Dsonar.scanner.skipJreProvisioning=true \
                            -Dsonar.qualitygate.wait=true \
                            -Dsonar.qualitygate.timeout=180
                    '''
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'target/sonar/report-task.txt', allowEmptyArchive: true
        }
        success {
            archiveArtifacts artifacts: 'target/tp-pipeline.jar', fingerprint: true
        }
    }
}
