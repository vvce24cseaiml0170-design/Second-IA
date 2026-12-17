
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

        stage('Application Package') {
            steps {
                echo 'Maven JAR and JaCoCo report generated.'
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
    }
}
