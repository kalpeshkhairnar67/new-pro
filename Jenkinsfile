pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checkout from GitHub'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ecommerce-app:${BUILD_NUMBER} .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                        docker tag ecommerce-app:${BUILD_NUMBER} "$DOCKER_USER/ecommerce-app:${BUILD_NUMBER}"

                        docker push "$DOCKER_USER/ecommerce-app:${BUILD_NUMBER}"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Docker image pushed successfully. Deployment will be done next.'
            }
        }
    }
}
