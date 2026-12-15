pipeline {
    agent any
    stages {
        stage('build') {
            steps {
                echo "This pipeline script triggered via GitHub webhook-$NODE_NAME"
                sh 'echo Integrating Jenkins Pipeline with GitHub Webhook using Jenkinsfile'
                sh "mkdir halit-$NODE_NAME-new"
            }
        }
    }
}