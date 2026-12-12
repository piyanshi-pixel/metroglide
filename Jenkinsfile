
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out MetroGlide source code'
                checkout scm
            }
        }

        stage('Verify PHP') {
            steps {
                bat 'php --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'composer install --no-interaction --prefer-dist'
            }
        }

        stage('Prepare Laravel') {
            steps {
                bat 'if not exist .env copy .env.example .env'
                bat 'php artisan key:generate'
                bat 'php artisan config:clear'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'php artisan test'
            }
        }
    }

    post {
        success {
            echo 'MetroGlide CI pipeline completed successfully!'
        }
        failure {
            echo 'MetroGlide CI pipeline failed. Check the console output.'
        }
    }
}
