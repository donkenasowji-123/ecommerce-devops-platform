pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        SERVICE_DIR = 'services/user-service'
        DOCKER_IMAGE = 'sowjanyad12/ecommerce-user-service'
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

        stage('SonarQube Analysis') {
            steps {
                dir("${SERVICE_DIR}") {
                    withSonarQubeEnv('sonarcloud') {
                        withEnv(["SONAR_TOKEN=${env.SONAR_AUTH_TOKEN}"]) {
                            sh '''
                                test -n "$SONAR_TOKEN" || {
                                    echo "ERROR: SonarQube token is missing"
                                    exit 1
                                }

                                ./mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                                    -Dsonar.projectKey=donkenasowji-123_ecommerce-devops-platform \
                                    -Dsonar.organization=donkenasowji-123 \
                                    -Dsonar.host.url=https://sonarcloud.io
                            '''
                        }
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir("${SERVICE_DIR}") {
                    sh '''
                        docker build \
                            -t ${DOCKER_IMAGE}:${BUILD_NUMBER} \
                            -t ${DOCKER_IMAGE}:latest \
                            -f Dockerfile .
                    '''
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        export DOCKER_CONFIG="$(mktemp -d)"
                        trap 'docker logout >/dev/null 2>&1 || true; rm -rf "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$DOCKERHUB_TOKEN" | docker login \
                            --username "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'User Service CI/CD image pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}
