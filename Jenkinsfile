pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Pipeline is working successfully!'
            }
        }
    stage('Build Docker Image') {
            steps {
                sh 'docker build -t enterprise-devops-project:v1 .'
    }
}
