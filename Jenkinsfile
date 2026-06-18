pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                // Clones your main branch from GitHub using your configured credentials
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Building your application...'
                // Add your build commands here (e.g., sh 'npm install' or sh 'mvn clean package')
            }
        }
        stage('Test') {
            steps {
                echo 'Running unit tests...'
                // Add your testing commands here (e.g., sh 'npm test' or sh 'mvn test')
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application to environment...'
            }
        }
    }
}
