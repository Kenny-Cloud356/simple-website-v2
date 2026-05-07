pipeline {
    agent any

    environment {
        IMAGE_NAME     = 'simple-website'
        CONTAINER_NAME = 'simple-website'
        HOST_PORT      = '3000'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        -p ${HOST_PORT}:80 \
                        ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh 'sleep 3 && curl -fsS http://localhost:${HOST_PORT} > /dev/null'
            }
        }
    }

    post {
        success { echo "Deployed ${IMAGE_NAME}:${BUILD_NUMBER} on port ${HOST_PORT}" }
        failure { echo 'Deployment failed.' }
    }
}
