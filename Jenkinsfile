// =============================================================================
//  Pipeline Jenkins - BACKEND (Spring Boot / Maven / Docker)
//  1. Déclenchement automatique sur push GitHub
//  2. Récupération du projet
//  3. Tests unitaires (+ couverture JaCoCo)
//  4. Analyse SonarQube + Quality Gate
//  5. Livrable JAR dans backend/target (uniquement si Quality Gate OK)
//  6. Build de l'image Docker
//  7. Push de l'image sur Docker Hub
// =============================================================================
pipeline {
    agent any

    tools {
        maven 'M3'
        jdk   'JDK21'
    }

    triggers {
        githubPush()
    }

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        BACKEND_DIR      = 'backend'
        IMAGE_NAME       = 'gestion-projets-backend'
        DOCKER_CRED_ID   = 'dockerhub-credentials'
        SONAR_SERVER     = 'SonarQube'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Tests unitaires') {
            steps {
                dir("${BACKEND_DIR}") {
                    sh 'mvn -B clean test'
                }
            }
            post {
                always {
                    junit testResults: "${BACKEND_DIR}/target/surefire-reports/*.xml",
                          allowEmptyResults: true
                }
            }
        }

        // --- Atelier 6 : analyse de la qualité du code ------------------------
        stage('SonarQube') {
            steps {
                dir("${BACKEND_DIR}") {
                    withSonarQubeEnv("${SONAR_SERVER}") {
                        // ✅ CORRECTION ICI : Utilisation du nom complet du plugin Maven Sonar
                        sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.host.url=$SONAR_HOST_URL -Dsonar.token=$SONAR_AUTH_TOKEN'
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            steps {
                dir("${BACKEND_DIR}") {
                    sh 'mvn -B package -DskipTests'
                }
            }
        }

        stage('Archivage du livrable') {
            steps {
                archiveArtifacts artifacts: "${BACKEND_DIR}/target/*.jar",
                                 excludes: "${BACKEND_DIR}/target/*.original",
                                 fingerprint: true
            }
        }

        // --- 5) Build de l'image Docker --------------------------------------
        stage('Build image Docker') {
            steps {
                dir("${BACKEND_DIR}") {
                    sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
                }
            }
        }

        // --- 6) Push sur Docker Hub ------------------------------------------
        stage('Push Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${DOCKER_CRED_ID}",
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker tag ${IMAGE_NAME}:${BUILD_NUMBER} $DH_USER/${IMAGE_NAME}:${BUILD_NUMBER}
                        docker tag ${IMAGE_NAME}:${BUILD_NUMBER} $DH_USER/${IMAGE_NAME}:latest
                        docker push $DH_USER/${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push $DH_USER/${IMAGE_NAME}:latest
                    '''
                }
            }
            post {
                always {
                    sh 'docker logout || true'
                }
            }
        }
    }

    post {
        success { echo 'Build OK - JAR dans backend/target, image poussée sur Docker Hub.' }
        failure { echo 'Build en échec - consulter la Console Output.' }
    }
}