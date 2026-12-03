pipeline {
    agent any

    environment {
        IMAGE_NAME = 'mulayamitc/auto-web'
    }

    stages {
        stage('Java Version....') {
            steps {
                echo 'Checking java version for confirmation...'
                bat 'java --version'
            }
        }
        stage('Docker Version....') {
            steps {
                echo 'Checking docker version...'
                bat 'docker --version'
            }
        }

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
                steps {
                    script {
                        if (!fileExists('index.html')) {
                            error('index.html not found')
                        }

                        if (!fileExists('Dockerfile')) {
                            error('Dockerfile not found')
                        }
                      }
                    echo 'Required files are present.'
                }
            }

            stage('Debug') {
              steps {
                bat 'echo IMAGE_NAME=%IMAGE_NAME%'
                bat 'echo BUILD_NUMBER=%BUILD_NUMBER%'
              }
            }

        stage('Build') {
            steps {
                   bat 'docker build -t %IMAGE_NAME%:%BUILD_NUMBER% .'
                   bat 'docker tag %IMAGE_NAME%:%BUILD_NUMBER% %IMAGE_NAME%:latest'
                 }
        }

        
        stage('Publish') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'dockerhub-creds',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_TOKEN'
            )
        ]) {
            bat '''
            echo %DOCKER_TOKEN% | docker login -u %DOCKER_USER% --password-stdin
            docker push %IMAGE_NAME%:%BUILD_NUMBER%
            docker push %IMAGE_NAME%:latest
            docker logout
            '''
        }
    }
 }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Review the console output.'
        }

        always {
            bat 'docker logout || true'
        }
    }
}