pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checkout from GitHub'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t ecommerce-app:${BUILD_NUMBER} .'
            }
        }

        stage('Deploy') {
            steps {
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
            }
        }
    }
}
