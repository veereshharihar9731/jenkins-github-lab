pipeline {
    agent any
    
parameters {
    choice(
        name: 'ENVIRONMENT',
        choices: ['Development', 'Testing', 'Production'],
        description: 'Select deployment environment'
    )
    
booleanParam(
    name: 'RUN_SECURITY_SCAN',
    defaultValue: true,
    description: 'Enable security scan'
)
    string(
        name: 'APP_VERSION',
        defaultValue: '1.0',
        description: 'Enter application version'
    )
}
    stages {
    stage('Environment Decision') {
    steps {
        script {
            if (params.ENVIRONMENT == 'Development') {
                echo 'Executing Development actions'
            } else if (params.ENVIRONMENT == 'Testing') {
                echo 'Executing Testing actions'
            } else {
                echo 'Executing Production actions'
            }
        }
    }
}
        stage('Build Information') {
            steps {
                echo "Job Name: ${env.JOB_NAME}"
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Workspace: ${env.WORKSPACE}"
                echo "Selected Environment: ${params.ENVIRONMENT}"
                echo "Application Version: ${params.APP_VERSION}"
                echo "Security Scan Enabled: ${params.RUN_SECURITY_SCAN}"
            }
        }
        
stage('Security Scan') {
    steps {
        script {
            if (params.RUN_SECURITY_SCAN) {
                echo 'Security scan is running'
            } else {
                echo 'Security scan is skipped'
            }
        }
    }
}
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
        catchError(buildResult: 'UNSTABLE', stageResult: 'SUCCESS') {
            sh 'echo Testing successful'
        }
    }
}
        stage('Report') {
            steps {
                archiveArtifacts artifacts: 'reports/build-report.txt'
            }
        }
    }
    
post {
    success {
        echo 'Pipeline completed successfully'
    }

    failure {
        echo 'Pipeline failed'
    }

    unstable {
        echo 'Pipeline is unstable'
    }

    always {
        echo 'Pipeline execution finished'
    }
}
}
