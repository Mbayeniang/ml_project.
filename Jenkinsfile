pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Mbayeniang/ml_project.git'
            }
        }

        stage('Build Backend') {
            steps {
                sh 'echo "Building backend container..."'
                sh 'docker build -t ml-backend ./backend'
            }
        }

        stage('Build Frontend') {
            steps {
                sh 'echo "Building frontend container..."'
                sh 'docker build -t ml-frontend ./frontend'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'echo "Applying Kubernetes manifests..."'
                sh 'kubectl apply -f manifests/'
            }
        }
    }
}
