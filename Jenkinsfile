
pipeline {
    agent {
        label 'agent1'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE = 'prince765/jenkins-react-app'
        DEPLOY_HOST = '172.31.9.122'
        DEPLOY_USER = 'ubuntu'
    }

    stages {

        stage('Code Checkout') {
            steps {
                echo 'Cloning source code...'

                git url: 'https://github.com/PrinceKumar101/Jenkins-devops-agents',
                    branch: 'main'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image...'

                sh '''
                    docker build -t $IMAGE:latest .
                '''
            }
        }

        stage('Registry Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-registry-cred',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set -eu

                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" \
                            --password-stdin

                        docker push "$IMAGE:latest"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application to EC2...'

                sshagent(credentials: ['deployment-ssh']) {

                    sh '''
                        set -eu

                        ssh "$DEPLOY_USER@$DEPLOY_HOST" "

                            docker pull '$IMAGE:latest'

                            docker rm -f jenkins-react-app || true

                            docker run -d \
                                --name jenkins-react-app \
                                -p 80:80 \
                                '$IMAGE:latest'
                        "
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    curl -f --retry 5 \
                        --retry-delay 3 \
                        --retry-connrefused \
                        http://$DEPLOY_HOST/
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }

        always {
            echo 'Pipeline execution finished!'
        }
    }
}
