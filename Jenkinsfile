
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
                echo 'Building Docker image...'
                sh 'docker build -t nodejs-demo-app .'

                echo 'Deploying application container...'
                sh '''
                    docker rm -f nodejs-demo-task2 || true
                    docker run -d \
                        --name nodejs-demo-task2 \
                        -p 3000:3000 \
                        nodejs-demo-app:latest
                '''
            }
        }
    }
}

