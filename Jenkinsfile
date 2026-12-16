
pipeline {
    agent any

    tools {
        // Le nom doit correspondre à votre installation Jenkins
        nodejs 'nodejs16'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Recuperation du projet depuis GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Build Application') {
            steps {
                sh 'CI=false npm run build'
            }
        }

        stage('Test SonarScanner') {
            steps {
                script {
                    def scannerHome = tool(
                        name: 'SonarScanner-Local',
                        type: 'hudson.plugins.sonar.SonarRunnerInstallation'
                    )

                    echo "Scanner Home = ${scannerHome}"

                    sh """
                        ls -la "${scannerHome}"
                        ls -la "${scannerHome}/bin"
                        "${scannerHome}/bin/sonar-scanner" --version
                    """
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }
}
