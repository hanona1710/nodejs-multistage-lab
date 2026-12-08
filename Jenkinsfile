pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t nodejs-multistage:latest .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                    docker rm -f nodejs-app || true
                    docker run -d --name nodejs-app -p 3000:3000 nodejs-multistage:latest
                '''
            }
        }

        stage('Test Application') {
            steps {
                sh 'curl -f http://localhost:3000'
            }
        }
    }

    post {
        always {
            echo 'Node.js pipeline finished!'
        }
    }
}
