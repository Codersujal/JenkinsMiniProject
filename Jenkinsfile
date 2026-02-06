pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/Codersujal/JenkinsMiniProject.git'
            }
        }

        stage('Setup Python Environment') {
            steps {
                bat '''
                python -m venv venv
                venv\\Scripts\\pip install --upgrade pip
                venv\\Scripts\\pip install -r requirements.txt
                '''
            }
        }

        stage('Run Unit Tests') {
            steps {
                bat '''
                set PYTHONPATH=.
                venv\\Scripts\\pytest -v
                '''
            }
        }

    }

    post {
        success {
            echo 'Build Successful! '
        }
        failure {
            echo 'Build Failed! '
        }
    }
}
