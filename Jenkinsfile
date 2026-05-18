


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

        stage('Docker') {

            steps {

                sh 'docker --version'

            }
        }

    }
}
