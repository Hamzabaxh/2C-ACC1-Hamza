pipeline {
    agent any

    parameters {
        booleanParam(name: 'RUN_SONAR', defaultValue: false, description: 'Cocher si SonarQube est demarre')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package'
                }
            }
        }
        stage('Analyse SonarQube') {
            when {
                expression { params.RUN_SONAR }
            }
            steps {
                dir('backend') {
                    withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                        sh './mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.token=$SONAR_TOKEN -Dsonar.projectKey=2C-ACC1-Hamza'
                    }
                }
            }
        }
        stage('Build image Docker') {
            steps {
                dir('backend') {
                    sh 'docker build -t hamza_2c-acc1_gestionprojets:latest .'
                }
            }
        }
        stage('Deploiement Docker') {
            steps {
                sh 'docker compose up -d'
            }
        }
    }
}
