pipeline {
    agent any

    environment {
        IMAGE_NAME = 'krithik1805/ecommerce'
    }

    stages {
        stage('Clone Code') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-creds',
                    url: 'https://github.com/krithikesh18/cicd-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t krithik1805/ecommerce .'
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([string(
                    credentialsId: 'dockerhub-token',
                    variable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        docker login -u krithik1805 -p $DOCKER_TOKEN
                        docker push krithik1805/ecommerce
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
            }
        }
    }

    post {
        success {
            echo 'Pipeline Success! Site is Live!'
        }
        failure {
            echo 'Pipeline Failed! Check logs!'
        }
    }
}
