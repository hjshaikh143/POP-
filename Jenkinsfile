pipeline {
    agent {
        label 'website=slave2'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = 'pop-website'
        CONTAINER_NAME = 'pop-website'
        PORT = '80'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading website source code'
                checkout scm
                echo 'GitHub checkout completed'
            }
        }

        stage('Create Dockerfile') {
            steps {
                writeFile file: 'Dockerfile', text: '''
FROM nginx:alpine
COPY . /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
'''

                writeFile file: '.dockerignore', text: '''
.git
.gitignore
'''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                      --name ${CONTAINER_NAME} \
                      --restart unless-stopped \
                      -p ${PORT}:80 \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker exec ${CONTAINER_NAME} nginx -t

                    docker inspect \
                      --format='Container status: {{.State.Status}}' \
                      ${CONTAINER_NAME}

                    echo "Deployment completed successfully"
                '''
            }
        }
    }

    post {
        success {
            echo 'Website deployed successfully!'
            echo 'Website URL: http://13.233.117.21'
        }

        failure {
            echo 'Deployment failed. Check console output.'
        }
    }
}
