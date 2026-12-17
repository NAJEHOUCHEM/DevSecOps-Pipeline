
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 45, unit: 'MINUTES')
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    tools {
        nodejs 'nodejs16'
    }

    environment {
        TRIVY_CACHE_DIR = '/var/lib/jenkins/.cache/trivy'
        npm_config_cache = '/var/lib/jenkins/.cache/npm'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checkout GitHub repository'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Node.js dependencies'

                sh '''
                    mkdir -p "$npm_config_cache"
                    npm ci \
                      --prefer-offline \
                      --no-audit \
                      --no-fund \
                      --fetch-retries=5 \
                      --fetch-retry-mintimeout=20000 \
                      --fetch-retry-maxtimeout=120000 \
                      --fetch-timeout=300000
                '''
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building React application'

                sh '''
                    CI=false npm run build
                '''
            }
        }

        stage('Security and Code Analysis') {

            parallel {

                stage('Trivy Security Scan') {
                    steps {
                        echo 'Starting Trivy security scan'

                        sh '''
                            mkdir -p "$TRIVY_CACHE_DIR"

                            trivy fs \
                              --cache-dir "$TRIVY_CACHE_DIR" \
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
            }
        }

        stage('Quality Gate') {
            steps {
                echo 'Waiting for SonarQube Quality Gate'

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
            echo 'DevSecOps Pipeline failed. Check the logs.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
