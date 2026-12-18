pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo "Checking Python installation..."

                bat 'python --version'

                echo "Verifying Python syntax..."

                bat 'python -m py_compile app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo "Checking Docker installation..."

                bat 'docker --version'

                echo "Building Docker Image..."

                bat """
                docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} .
                docker tag ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ${REGISTRY}/${IMAGE_NAME}:latest
                """
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo "Pushing Docker Images..."

                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"

                bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"

            echo "Docker image successfully created and pushed."
        }

        failure {
            echo "Pipeline failed. Please check the console output."
        }
    }
}
