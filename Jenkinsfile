pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                sh 'docker build -t python-app .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop python-app || true
                docker rm python-app || true

                docker run -d \
                --name python-app \
                -p 5000:5000 \
                python-app
                '''
            }
        }
    }
}
