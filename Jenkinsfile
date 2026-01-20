pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "suryaprakashl/node-capstone-app:1.0"
    }

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Surya-Prakash-26/node-capstone-project-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([string(credentialsId: 'dockerhub-token', variable: 'DOCKER_TOKEN')]) {
                    sh 'echo $DOCKER_TOKEN | docker login -u suryaprakashl --password-stdin'
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker push $DOCKER_IMAGE'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker rm -f capstone-app || true
                docker run -d -p 3000:3000 --name capstone-app $DOCKER_IMAGE
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Capstone pipeline executed successfully!"
        }
        failure {
            echo "❌ Capstone pipeline failed!"
        }
    }
}

