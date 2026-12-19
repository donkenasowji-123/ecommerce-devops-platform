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
                    withEnv([
                        'SPRING_DATASOURCE_URL=jdbc:postgresql://ecommerce-postgres:5432/ecommerce_users',
                        'SPRING_DATASOURCE_USERNAME=ecommerce_admin'
                    ]) {
                        sh '''
                            set +x
                            export SPRING_DATASOURCE_PASSWORD="$(docker exec ecommerce-postgres printenv POSTGRES_PASSWORD)"
                            ./mvnw test
                            unset SPRING_DATASOURCE_PASSWORD
                        '''
                    }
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
