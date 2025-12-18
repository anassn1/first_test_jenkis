pipeline {
    agent any

    tools {
        jdk 'jdk17'
        maven 'maven3'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/WebAppClinicalMind/authentification'
            }
        }

        stage('Build & Test') {
            steps {
                sh 'mvn -B clean test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
            }
        }

        // Optionnel: déploiement
        stage('Deploy') {
            when { branch 'main' }
            steps {
                echo 'Deploy step (à adapter: docker run, scp du jar, etc.)'
            }
        }
    }
}
