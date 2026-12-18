pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    tools { go "1.27.3" }

    environment {
        EC2_HOST = '16.171.16.119'
        APP_NAME = 'myapp'
    }

    stages {
        stage('Build') {
            steps {
                dir('app') {
                    sh 'CGO_ENABLED=0 GOOS=linux go build -o myapp main.go'
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'ec2-ssh', keyFileVariable: 'SSH_KEY', usernameVariable: 'EC2_USER')]) {
                    sh '''
                        set -eu
                        scp -i "$SSH_KEY" -o StrictHostKeyChecking=no app/myapp "${EC2_USER}@${EC2_HOST}:/tmp/${APP_NAME}"

                        ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no "${EC2_USER}@${EC2_HOST}" "
                            set -eu
                            sudo install -m 0755 /tmp/${APP_NAME} /usr/local/bin/${APP_NAME}
                            rm -f /tmp/${APP_NAME}

                            sudo tee /etc/systemd/system/${APP_NAME}.service > /dev/null <<'EOF'
[Unit]
Description=${APP_NAME} HTTP server
After=network.target

[Service]
ExecStart=/usr/local/bin/${APP_NAME}
Restart=always
RestartSec=3
User=nobody

[Install]
WantedBy=multi-user.target
EOF

                            sudo systemctl daemon-reload
                            sudo systemctl enable ${APP_NAME}
                            sudo systemctl restart ${APP_NAME}
                            sleep 1
                            curl -fsS http://localhost:4444/
                        "
                    '''
                }
            }
        }
    }
}
