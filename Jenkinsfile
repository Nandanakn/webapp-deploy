pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Latest code pulled from GitHub'
            }
        }

        stage('Validate') {
            steps {
                bat 'if not exist index.html (echo index.html missing & exit /b 1)'
            }
        }

        stage('Deploy') {
            steps {
                bat '''
                robocopy "%WORKSPACE%" "C:\\xampp\\htdocs\\webapp" /E /XD .git /XF Jenkinsfile README.md
                if %ERRORLEVEL% LEQ 7 exit 0
                exit 1
                '''
            }
        }
    }

    post {
        success { echo 'Deployment successful' }
        failure { echo 'Deployment failed' }
    }
}
