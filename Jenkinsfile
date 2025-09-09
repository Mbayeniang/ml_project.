pipeline {
    agent any
    environment {
        DOCKER_USERNAME = 'niangsmb'
    }
    stages {
        stage('Build Images') {
            steps {
                sh 'docker build -t ${DOCKER_USERNAME}/ml-backend:latest ./backend'
                sh 'docker build -t ${DOCKER_USERNAME}/ml-frontend:latest ./frontend'
            }
        }
        
        stage('Push Images') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh 'echo $DOCKER_PASSWORD | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push ${DOCKER_USERNAME}/ml-backend:latest'
                    sh 'docker push ${DOCKER_USERNAME}/ml-frontend:latest'
                    sh 'docker logout'
                }
            }
        }
    }
    post {
        success {
            echo '✅ Build réussi!'
        }
        failure {
            echo '❌ Build échoué!'
        }
    }
}