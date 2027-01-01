pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/shreyabpatil/devops-cicd-project.git'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t devops-app:v1 .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker rm -f devops-container || true
                docker run -d \
                --name devops-container \
                -p 8081:80 devops-app:v1
                '''
            }
        }
    }
    post {
        success{
            echo 'CI/CD Pipeline executed successfully!'
        }
        failure{
            echo 'CI/CD Pipeline failed!'
        }
        always{
            echo 'Pipeline execution completed.'
        }
    }
}
