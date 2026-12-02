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
                echo 'Deployment will happen here'
            }
        }
    }
}
