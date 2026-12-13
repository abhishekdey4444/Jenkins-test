
pipeline {
    agent any

    triggers {
        githubPush()
    }

stage('Production Approval') {
    agent none
    steps {
        script {
            // Notify approvers
            emailext(
                subject: "Approval Required: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Approve or abort here: ${env.BUILD_URL}input/",
                to: "devops-leads@example.com"
            )

            // Wait for authorized approval and record who approved it
            timeout(time: 1, unit: 'HOURS') {
                env.APPROVED_BY = input(
                    message: 'Approve production release?',
                    ok: 'Approve',
                    submitter: 'release-managers,admin',
                    submitterParameter: 'APPROVER'
                )
            }
            echo "Deployment approved by: ${env.APPROVED_BY}"
        }
    }
}
}
