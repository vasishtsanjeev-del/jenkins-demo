pipeline {

    agent any

    stages {

        stage('Build') {

            steps {

                echo 'Building Application'

                sh 'date'
                sh 'hostname'

            }
        }

        stage('Test') {

            steps {

                echo 'Running Tests'

                sh 'java -version'

            }
        }

        stage('Docker Build') {

            steps {

                echo 'Building Docker Image'

                sh 'docker build -t jenkins-demo .'

            }
        }

        stage('Docker Run') {

            steps {

                echo 'Running Docker Container'

                sh 'docker rm -f jenkins-demo-container || true'

                sh 'docker run -d --name jenkins-demo-container -p 8081:80 jenkins-demo'

            }
        }

    }
}
