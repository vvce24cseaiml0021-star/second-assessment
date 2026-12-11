
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
        SONAR_URL = 'http://localhost:9000'
        SONAR_PROJECT_KEY = 'simple-calculator-jenkins'
    }

    stages {

        stage('Checkout SCM') {
            steps {
                echo 'Checking source code from SCM'
                checkout scm
            }
        }

        stage('Tool Install') {
            steps {
                echo 'Checking JDK and Maven'
                bat 'java -version'
                bat 'mvn -version'
            }
        }

        stage('Git Checkout') {
            steps {
                echo 'Source code is ready'
                bat 'dir'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Maven project'
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Maven tests'
                bat 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'sonar-token',
                        variable: 'second-assessment'
                    )
                ]) {
                    bat '''
                    mvn org.sonarsource.scanner.maven:sonar-maven-plugin:4.0.1.6619:sonar ^
                    -Dsonar.projectKey=%SONAR_PROJECT_KEY% ^
                    -Dsonar.host.url=%SONAR_URL% ^
                    -Dsonar.token=%SONAR_TOKEN%
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }

        always {
            echo 'Jenkins Pipeline execution finished.'
        }
    }
}
