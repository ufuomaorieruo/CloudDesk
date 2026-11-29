
pipeline {
    agent any

    environment {
        APP_HOST = '172.31.20.137'
        APP_USER = 'ubuntu'
        APP_DIR = '/var/www/clouddesk'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading CloudDesk source code'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing application dependencies'
                sh 'npm ci'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running automated tests'
                sh 'npm test'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building CloudDesk application'
                sh 'npm run build'
            }
        }

        stage('Package Application') {
            steps {
                echo 'Creating deployment archive'

                sh '''
                    tar -czf "/tmp/clouddesk-${BUILD_NUMBER}.tar.gz" \
                    --exclude=.git \
                    --exclude=node_modules \
                    --exclude=.github \
                    --exclude=.env \
                    -C "$WORKSPACE" .
                '''

                echo 'Application packaged successfully'
            }
        }

        stage('Deploy to EC2') {
            steps {
                sshagent(credentials: ['clouddesk-ec2-key']) {
                    sh '''
                        echo "Copying application to EC2"

                        scp -o StrictHostKeyChecking=accept-new \
                        "/tmp/clouddesk-${BUILD_NUMBER}.tar.gz" \
                        "$APP_USER@$APP_HOST:/home/$APP_USER/"

                        echo "Deploying application"

                        ssh -o StrictHostKeyChecking=accept-new \
                        "$APP_USER@$APP_HOST" "
                            set -e

                            mkdir -p $APP_DIR

                            tar -xzf /home/$APP_USER/clouddesk-${BUILD_NUMBER}.tar.gz \
                            -C $APP_DIR

                            cd $APP_DIR

                            npm ci --omit=dev

                            pm2 startOrReload ecosystem.config.cjs --update-env

                            pm2 save

                            rm -f /home/$APP_USER/clouddesk-${BUILD_NUMBER}.tar.gz

                            echo 'CloudDesk deployment completed successfully'
                        "
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CloudDesk deployed successfully!'
        }

        failure {
            echo 'Deployment failed. Check the console output.'
        }
    }
}
