pipeline {
    agent any

    environment {
        PATH       = "/usr/local/bin:/opt/homebrew/bin:${env.PATH}"
        IMAGE_NAME = 'wine-api'
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
        CONTAINER  = 'wine-container'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/AnshParmar123/mlops-docker.git'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker rm -f $CONTAINER || true'
                sh 'docker run -d -p 8000:8000 --name $CONTAINER $IMAGE_NAME:$IMAGE_TAG'
                sleep time: 15, unit: 'SECONDS'
            }
        }

        stage('Test API') {
            steps {
                sh 'python3 -m venv .venv'
                sh '.venv/bin/pip install -q requests'
                sh '.venv/bin/python test_api.py'
            }
        }

        stage('Deploy') {
            steps {
                echo "Image ${env.IMAGE_NAME}:${env.IMAGE_TAG} passed tests and is running."
            }
        }
    }

    post {
        failure {
            sh 'docker logs $CONTAINER || true'
            sh 'docker rm -f $CONTAINER || true'
        }
        always {
            echo 'Pipeline finished.'
        }
    }
}
