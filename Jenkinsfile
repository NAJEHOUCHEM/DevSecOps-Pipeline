
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 45, unit: 'MINUTES')
    }

    tools {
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
                echo 'Installation des dependances Node.js'
                sh 'npm ci'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Construction de l application'
                sh 'CI=false npm run build'
            }
        }

        stage('Trivy Security Scan') {
            steps {
                echo 'Starting Trivy security scan...'

                sh '''
                    trivy fs \
                      --timeout 20m \
                      --scanners vuln,misconfig,secret \
                      --severity HIGH,CRITICAL \
                      --skip-dirs node_modules \
                      --skip-dirs build \
                      --skip-dirs .git \
                      --format json \
                      --output trivy-report.json \
                      .
                '''
            }

            post {
                always {
                    archiveArtifacts(
                        artifacts: 'trivy-report.json',
                        allowEmptyArchive: true
                    )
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
                echo 'Waiting for SonarQube Quality Gate...'

                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }

    post {
        success {
            echo 'DevSecOps Pipeline completed successfully!'
        }

        failure {
            echo 'DevSecOps Pipeline failed. Please check the logs.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
