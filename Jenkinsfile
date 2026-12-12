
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
                bat '"C:/xampp/php/php.exe" --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:\\Users\\ptrus\\composer\\composer.bat" install --no-interaction --prefer-dist'
            }
        }

        stage('Prepare Laravel') {
            steps {
                bat 'if not exist .env copy .env.example .env'
                bat '"C:/xampp/php/php.exe" artisan key:generate'
                bat '"C:/xampp/php/php.exe" artisan config:clear'
            }
        }

        stage('Run Tests') {
            steps {
                bat '"C:/xampp/php/php.exe" artisan test'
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
