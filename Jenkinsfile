pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Compiling Java project...'
                // 'bat' is the command for Windows
                bat 'javac HelloWorld.java' 
            }
        }
        stage('Test') {
            steps {
                echo 'Running the application...'
                // This runs the compiled Java code
                bat 'java HelloWorld' 
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploy step: simulate deployment'
            }
        }
    }
}