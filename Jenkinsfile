
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn -B clean verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar -Dsonar.projectKey=Second-IA -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml'
                }
            }
        }

        stage('Application Package') {
            steps {
                echo 'Second-IA JAR, tests and SonarQube analysis completed.'
            }
        }
    }

    post {
        success {
            echo 'Second-IA pipeline completed successfully!'
        }

        failure {
            echo 'Second-IA pipeline failed. Check the console output.'
        }

        always {
            echo 'Second-IA pipeline execution finished.'
        }
    }
}