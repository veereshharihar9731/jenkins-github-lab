
pipeline {
    agent none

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
            agent { label 'Linux-Agent' }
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
            agent { label 'Linux-Agent' }
            steps {
                echo "Job Name: ${env.JOB_NAME}"
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Workspace: ${env.WORKSPACE}"
                echo "Environment: ${params.ENVIRONMENT}"
                echo "Application Version: ${params.APP_VERSION}"
                echo "Security Scan: ${params.RUN_SECURITY_SCAN}"
            }
        }

        stage('Security Scan') {
            agent { label 'Linux-Agent' }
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
            agent { label 'Linux-Agent' }
            steps {
                echo 'Source code downloaded from GitHub'
            }
        }

        stage('Parallel Execution') {
            parallel {
                stage('Build on Linux-Agent') {
                    agent { label 'Linux-Agent' }
                    steps {
                        echo 'Building application on Linux-Agent'
                        sh '''
                            test -f index.html
                            mkdir -p reports
                            echo "Application build successful" > reports/build-report.txt
                            sleep 10
                        '''
                        stash name: 'application-files', includes: 'index.html'
                        echo 'Build completed successfully'
                    }
                }

                stage('Test on new-one') {
                    agent { label 'new-one' }
                    options {
                        timeout(time: 1, unit: 'MINUTES')
                    }
                    steps {
                        unstash 'application-files'
                        sh '''
                            echo "Checking transferred application"
                            ls -l index.html
                            cat index.html
                            test -f index.html
                        '''
                        echo 'Application transfer and verification successful'
                    }
                }
            }
        }

        stage('Report') {
            agent { label 'Linux-Agent' }
            steps {
                archiveArtifacts artifacts: 'reports/build-report.txt,index.html'
                echo 'Build report and application archived successfully'
            }
        }

        stage('Deploy') {
            agent { label 'Linux-Agent' }
            steps {
                sh '''
                    mkdir -p /home/jenkins/deployments/demo-app
                    cp index.html /home/jenkins/deployments/demo-app/
                    echo "Application deployed successfully"
                    cat /home/jenkins/deployments/demo-app/index.html
                '''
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
