pipeline {
    agent any

    environment {
       local-registry = "localhost:5000"
        img1 = "abh-app"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat 'C:\Users\STUDENT\AppData\Local\Programs\Python\Python313\python.exe app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "docker build -t ${local-registry}/${img1}:${BUILD_NUMBER} -t ${local-registry}/${img1}:latest ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "docker push ${local-registry}/${img1}:${build1}"
                bat "docker push ${local-registry}/${img1}:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${local-registry}/${img1}:${build1} is available locally and in the registry."
        }
    }
}
