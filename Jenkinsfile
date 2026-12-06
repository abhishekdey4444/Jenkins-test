
pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
            }
        }

        stage('Build') {
            steps {
                echo 'Build started successfully!'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application...'
            }
        }
    }
}
