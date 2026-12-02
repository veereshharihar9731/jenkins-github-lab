pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code downloaded from GitHub'
            }
        }

        stage('Build') {
            steps {
                sh '''
                    echo "Starting application build"
                    test -f index.html
                    mkdir -p reports
                    echo "Application build successful" > reports/build-report.txt
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    echo "Testing application"
                    grep -q "html" index.html
                    echo "HTML file validation successful"
                '''
            }
        }

        stage('Report') {
            steps {
                archiveArtifacts artifacts: 'reports/build-report.txt'
            }
        }
    }
}
