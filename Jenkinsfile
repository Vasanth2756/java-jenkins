
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Downloading the resources from GitHub'
                checkout scm
            }
        }

        stage('Check Java') {
            steps {
                sh 'java --version'
                sh 'javac --version'
            }
        }

        stage('Compile Java Code') {
            steps {
                echo 'Compiling Java Hello app'
                sh 'javac Hello.java'
            }
        }

        stage('Run Java Code') {
            steps {
                echo 'Executing Java Hello app'
                sh 'java Hello'
            }
        }
    }
}
