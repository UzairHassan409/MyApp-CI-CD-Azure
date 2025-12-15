pipeline {
    agent any

    environment {
        DEPLOY_DIR = "/var/www/html"
    }

    stages {
        stage('Pull Code') {
            steps {
                git branch: 'main', url: 'https://github.com/UzairHassan409/MyApp-CI-CD-Azure.git'
            }
        }
        stage('Build') {
            steps {
                sh 'echo "Building project..."'
            }
        }
        stage('Test') {
            steps {
                sh 'echo "Running tests..."'
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                mkdir -p $DEPLOY_DIR
                cp -r * $DEPLOY_DIR/
                echo "App deployed successfully!"
                '''
            }
        }
    }
}
