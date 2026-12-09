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
                    script {
                        env.IMAGE = "docker.io/${env.HUB_USER}/cs406-app:${env.BUILD_NUMBER}"
                    }
                    sh 'docker build -t "$IMAGE" app'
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
                        docker push "$IMAGE"
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'target-ssh', keyFileVariable: 'SSH_KEY')]) {
                    sh '''
                        ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no laborant@docker "
                            set -e
                            docker pull '$IMAGE'
                            docker rm -f cs406-app || true
                            docker run -d --name cs406-app --restart unless-stopped -p 4444:4444 '$IMAGE'
                        "
                    '''
                }
            }
        }
    }
}
