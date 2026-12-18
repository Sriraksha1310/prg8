pipeline {
agent any
environment {
REGISTRY = "localhost:5000"
IMAGE_NAME = "student-demo-app"
PYTHON = "C:/Users/HP/AppData/Local/Programs/Python/Python314/python.exe"
DOCKER = "C:/Program Files/Docker/Docker/resources/bin/docker.exe"
}
stages {
stage('1. Checkout Code') {
steps {
checkout scm
}
}
stage('2. Application Build & Test') {
steps {
echo "Verifying Python syntax..."
bat '%PYTHON% -m py_compile app.py'
}
}
stage('3. Build & Tag Docker Image') {
steps {
echo "Building image tagged with Build #${env.BUILD_NUMBER} and latest..."

bat "%DOCKER% build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."

}
}
stage('Push Image to Registry') {
    steps {
        bat '"C:/Program Files/Docker/Docker/resources/bin/docker.exe" push localhost:5000/student-demo-app:%BUILD_NUMBER%'
        bat '"C:/Program Files/Docker/Docker/resources/bin/docker.exe" push localhost:5000/student-demo-app:latest'
    }
}
}
}
}
post {
success {
echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
}
}
}
