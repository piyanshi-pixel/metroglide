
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
                bat 'set "PATH=C:\\php8.3ts;C:\\Users\\ptrus\\composer;%PATH%" && php --version'
            }
        }

        stage('Verify Composer') {
            steps {
                bat 'set "PATH=C:\\php8.3ts;C:\\Users\\ptrus\\composer;%PATH%" && composer --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'set "PATH=C:\\php8.3ts;C:\\Users\\ptrus\\composer;%PATH%" && composer install --no-interaction --prefer-dist'
            }
        }

        stage('Prepare Laravel') {
            steps {
                bat 'if not exist .env copy .env.example .env'
                bat 'set "PATH=C:\\php8.3ts;%PATH%" && php artisan key:generate'
                bat 'set "PATH=C:\\php8.3ts;%PATH%" && php artisan config:clear'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'set "PATH=C:\\php8.3ts;%PATH%" && php artisan test'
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
