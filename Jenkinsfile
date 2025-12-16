pipeline {
    agent any

    stages {

        stage('Get Code') {
            steps {
                echo 'Code is already present'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t demo-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker stop demo || true
                docker rm demo || true
                docker run -d --name demo -p 8082:80 demo-app
                '''
            }
        }
    }
}
