
pipeline {
    agent none

    stages {
        stage('Production Approval') {
            agent any

            steps {
                script {
                    // Notify approvers
                    emailext(
                        subject: "Approval Required: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                        body: "Approve or abort here: ${env.BUILD_URL}input/",
                        to: "abhishekdey4444@gmail.com"
                    )

                    // Wait for authorized approval
                    timeout(time: 1, unit: 'HOURS') {
                        def approver = input(
                            message: 'Approve production release?',
                            ok: 'Approve',
                            submitter: 'release-managers,admin',
                            submitterParameter: 'APPROVER'
                        )

                        env.APPROVED_BY = approver
                    }

                    echo "Deployment approved by: ${env.APPROVED_BY}"
                }
            }
        }

        stage('Production Deployment') {
            agent any

            steps {
                echo "Production deployment approved by: ${env.APPROVED_BY}"
                echo "Starting production deployment..."
                
                // Add your deployment commands here
            }
        }
    }
}
