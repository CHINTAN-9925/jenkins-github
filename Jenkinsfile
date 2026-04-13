pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/CHINTAN-9925/jenkins-github'
            }
        }

        stage('Clean Old Containers') {
            steps {
                bat 'docker rm -f dbservice || exit 0'
                bat 'docker rm -f webapp || exit 0'
            }
        }

        stage('Deploy Containers') {
            steps {
                bat 'docker compose down --remove-orphans'
                bat 'docker compose build'
                bat 'docker compose up -d'
            }
        }

        stage('Check Running Containers') {
            steps {
                bat 'docker ps'
            }
        }

    }

    post {
        success {
            echo 'Deployment successful. Containers are running.'
        }
        failure {
            echo 'Deployment failed.'
            bat 'docker compose down --remove-orphans'
        }
    }
}