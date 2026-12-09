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

        stage('Build Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'HUB_USER', passwordVariable: 'HUB_TOKEN')]) {
                    sh 'docker build -t "docker.io/$HUB_USER/cs406-app:$BUILD_NUMBER" app'
                }
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'HUB_USER', passwordVariable: 'HUB_TOKEN')]) {
                    sh '''
                        set +x
                        printf '%s' "$HUB_TOKEN" | docker login --username "$HUB_USER" --password-stdin
                        trap 'docker logout' EXIT
                        docker push "docker.io/$HUB_USER/cs406-app:$BUILD_NUMBER"
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'target-ssh', keyFileVariable: 'SSH_KEY')]) {
                    sh 'scp -i $SSH_KEY -o StrictHostKeyChecking=no app/main laborant@target:~/'
                }
            }
        }
    }
}
