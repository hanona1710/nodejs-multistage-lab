
pipeline {
    agent any

    stages {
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
                sh '''
                    docker exec nodejs-app node -e '
                        const http = require("http");

                        http.get("http://127.0.0.1:3000", (res) => {
                            let body = "";

                            res.on("data", chunk => body += chunk);

                            res.on("end", () => {
                                console.log("HTTP Status:", res.statusCode);
                                console.log("Response:", body);

                                if (res.statusCode !== 200 ||
                                    !body.includes("Hello World from Node.js Docker!")) {
                                    process.exit(1);
                                }
                            });
                        }).on("error", err => {
                            console.error(err);
                            process.exit(1);
                        });
                    '
                '''
            }
        }
    }

    post {
        always {
            echo 'Node.js pipeline finished!'
        }

        success {
            echo 'Node.js application built, deployed, and tested successfully!'
        }
    }
}
