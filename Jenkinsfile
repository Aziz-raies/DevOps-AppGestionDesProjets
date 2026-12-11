pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS_ID = 'dockerhub-credentials'
        BACKEND_IMAGE = 'gestion-projets-backend'
        FRONTEND_IMAGE = 'gestion-projets-frontend'
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Push Images to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKERHUB_CREDENTIALS_ID}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                        docker build -t "$DOCKER_USER/${BACKEND_IMAGE}:${IMAGE_TAG}" \
                                     -t "$DOCKER_USER/${BACKEND_IMAGE}:latest" \
                                     ./backend

                        docker build -t "$DOCKER_USER/${FRONTEND_IMAGE}:${IMAGE_TAG}" \
                                     -t "$DOCKER_USER/${FRONTEND_IMAGE}:latest" \
                                     ./frontend

                        docker push "$DOCKER_USER/${BACKEND_IMAGE}:${IMAGE_TAG}"
                        docker push "$DOCKER_USER/${BACKEND_IMAGE}:latest"
                        docker push "$DOCKER_USER/${FRONTEND_IMAGE}:${IMAGE_TAG}"
                        docker push "$DOCKER_USER/${FRONTEND_IMAGE}:latest"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKERHUB_CREDENTIALS_ID}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        export DOCKERHUB_USERNAME="$DOCKER_USER"
                        docker-compose up -d --build
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker system prune -f || true'
        }
    }
}
