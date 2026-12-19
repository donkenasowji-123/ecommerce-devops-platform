pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        SERVICE_DIR = 'services/user-service'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                dir("${SERVICE_DIR}") {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package -DskipTests'
                }
            }
        }

        stage('Unit Tests') {
            steps {
                dir("${SERVICE_DIR}") {
                    sh './mvnw test'
                }
            }
        }
    }

    post {
        success {
            echo 'User Service CI pipeline completed successfully!'
        }
        failure {
            echo 'User Service CI pipeline failed. Check the stage logs.'
        }
    }
}
