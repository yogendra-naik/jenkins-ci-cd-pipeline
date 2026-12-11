
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Node.js application...'
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Node.js application...'
                sh 'npm test'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Preparing application for deployment...'
                sh 'docker build -t nodejs-demo-app .'
            }
        }
    }
}
