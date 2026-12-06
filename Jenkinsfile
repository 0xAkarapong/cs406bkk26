pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    tools { go "1.27.3" }

    stages {
        stage('Build') {
            steps {
                dir('app') {
                    sh "go build main.go"
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'target-ssh', keyFileVariable: 'SSH_KEY')]) {
                    sh 'scp -i $SSH_KEY -o StrictHostKeyChecking=no app/main laborant@target:/var/lib/jenkins/jobs/main/workspace/app'
                }
            }
        }
    }
}
