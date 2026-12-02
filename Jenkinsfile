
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

        stage('Deploy to EC2') {
            steps {
                sh '''
                    docker pull kalpesh7k/ecommerce-app:${BUILD_NUMBER}

                    docker stop ecommerce-web || true

                    docker rm ecommerce-web || true

                    docker run -d \
                        --name ecommerce-web \
                        -p 80:80 \
                        --restart unless-stopped \
                        kalpesh7k/ecommerce-app:${BUILD_NUMBER}
                '''
            }
        }
    }
}
