pipeline {

    agent any

    options {
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 --version

                    python3 -m venv .venv

                    .venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Building Python application'

                sh '''
                    .venv/bin/python app.py
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated tests'

                sh '''
                    .venv/bin/pytest -v \
                    --junitxml=test-results.xml
                '''
            }
        }
    }

    post {

        always {
            junit allowEmptyResults: true,
                  testResults: 'test-results.xml'
        }

        success {
            echo 'CI Pipeline completed successfully'
        }

        failure {
            echo 'CI Pipeline failed'
        }
    }
}
