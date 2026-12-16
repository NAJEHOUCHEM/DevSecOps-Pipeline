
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
        stage('Trivy Security Scan') {
            steps {
                sh '''
                    trivy fs \
                      --scanners vuln,misconfig,secret \
                      --severity HIGH,CRITICAL \
                      --format table \
                      .
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'trivy-report.json',
                             allowEmptyArchive: true
                }
            }
        }
        }
        
        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool(
                        name: 'SonarScanner-Local',
                        type: 'hudson.plugins.sonar.SonarRunnerInstallation'
                    )
                    withSonarQubeEnv('SonarQube-Local') {
                        sh """
                            "${scannerHome}/bin/sonar-scanner" \
                            -Dsonar.projectKey=DevSecOps-Pipeline \
                            -Dsonar.projectName=DevSecOps-Pipeline \
                            -Dsonar.projectVersion=1.0 \
                            -Dsonar.sources=src \
                            -Dsonar.sourceEncoding=UTF-8 \
                            -Dsonar.exclusions=**/node_modules/**,**/build/**,**/dist/**
                        """
                    }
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
