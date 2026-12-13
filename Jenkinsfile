pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    tools { go "1.27.3" }

    environment {
        IMAGE = "ttl.sh/cs406bkk26-myapp-${BUILD_NUMBER}:1h"
    }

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
                sh 'docker build -t "$IMAGE" app'
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push "$IMAGE"'
            }
        }

        stage('Deploy') {
            steps {
                withKubeConfig([credentialsId: 'kubeconfig', serverUrl: 'https://kubernetes:6443']) {
                    sh '''
                        sed "s|IMAGE_PLACEHOLDER|$IMAGE|g" app/pod.yaml | kubectl replace --force -f -
                        kubectl wait --for=condition=Ready pod/myapp --timeout=120s
                        kubectl get pod myapp -o wide
                    '''
                }
            }
        }
    }
}
