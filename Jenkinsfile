pipeline {
    environment {
        DOCKER_ID = "ehsanothman2025"
        DOCKER_IMAGE = "lioraapi"
        DOCKER_TAG = "v.${BUILD_ID}.0"
    }

    agent any

    stages {
        stage('Docker Build') {
            steps {
                sh '''
                docker rm -f jenkins || true
                docker build -t $DOCKER_ID/$DOCKER_IMAGE:$DOCKER_TAG .
                '''
            }
        }

        stage('Docker Run') {
            steps {
                sh '''
                docker run -d -p 80:80 --name jenkins $DOCKER_ID/$DOCKER_IMAGE:$DOCKER_TAG
                sleep 10
                '''
            }
        }

        stage('Test Acceptance') {
            steps {
                sh '''
                curl localhost
                '''
            }
        }

        stage('Docker Push') {
            environment {
                DOCKER_PASS = credentials("DOCKER_HUB_PASS")
            }
            steps {
                sh '''
                echo $DOCKER_PASS | docker login -u $DOCKER_ID --password-stdin
                docker push $DOCKER_ID/$DOCKER_IMAGE:$DOCKER_TAG
                '''
            }
        }

        stage('Deployment in dev') {
            environment {
                KUBECONFIG = credentials("config")
            }
            steps {
                sh '''
                rm -rf .kube
                mkdir .kube
                cat $KUBECONFIG > .kube/config

                cp fastapi/values.yaml values.yml
                sed -i "s+tag:.*+tag: ${DOCKER_TAG}+g" values.yml

                helm upgrade --install app fastapi --values=values.yml --namespace dev --create-namespace
                '''
            }
        }
    }
}
