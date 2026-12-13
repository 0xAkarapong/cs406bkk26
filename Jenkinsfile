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
                withCredentials([string(credentialsId: 'kubeconfig', variable: 'K8S_TOKEN')]) {
                    sh '''
                        set +x
                        KUBECTL="kubectl --server=https://kubernetes:6443 --token=$K8S_TOKEN --insecure-skip-tls-verify"
                        sed "s|IMAGE_PLACEHOLDER|$IMAGE|g" app/pod.yaml | $KUBECTL replace --force -f -
                        $KUBECTL wait --for=condition=Ready pod/myapp --timeout=120s
                        $KUBECTL get pod myapp -o wide
                    '''
                }
            }
        }
    }
}
