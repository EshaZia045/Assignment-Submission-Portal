pipeline {
    agent any
    options { disableConcurrentBuilds() }
    triggers { githubPush() }

    stages {
        stage('Docker Versions') {
            steps {
                sh 'docker version'
                sh 'docker compose version'
            }
        }
        stage('Build') {
            steps {
                sh 'docker build -t assignment-portal:$GIT_COMMIT .'
            }
        }
        stage('Test with Docker') {
            steps {
                sh '''
                    rm -rf reports && mkdir reports
                    set +e
                    docker run --name portal-test-run-$BUILD_NUMBER assignment-portal:$GIT_COMMIT \
                        python -m pytest -v -p no:cacheprovider --junitxml=/tmp/results.xml
                    code=$?
                    docker cp portal-test-run-$BUILD_NUMBER:/tmp/results.xml reports/docker.xml
                    exit $code
                '''
            }
        }
        stage('Test with Compose') {
            steps {
                sh '''
                    set +e
                    IMAGE_TAG=$GIT_COMMIT docker compose run --name portal-test-compose-$BUILD_NUMBER test \
                        python -m pytest -v -p no:cacheprovider --junitxml=/tmp/results.xml
                    code=$?
                    docker cp portal-test-compose-$BUILD_NUMBER:/tmp/results.xml reports/compose.xml
                    exit $code
                '''
            }
        }
        stage('Deploy') {
            steps {
                sh 'IMAGE_TAG=$GIT_COMMIT docker compose up -d --no-build portal'
                sh 'docker tag assignment-portal:$GIT_COMMIT assignment-portal:latest'
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker tag assignment-portal:$GIT_COMMIT "$DH_USER/assignment-portal:$GIT_COMMIT"
                        docker push "$DH_USER/assignment-portal:$GIT_COMMIT"
                    '''
                }
            }
        }
        stage('Health Check') {
            steps {
                sh '''
                    id=$(docker compose ps -q portal)
                    for i in $(seq 1 30); do
                        state=$(docker inspect -f '{{.State.Health.Status}}' "$id")
                        echo "Attempt $i: $state"
                        [ "$state" = "healthy" ] && break
                        sleep 2
                    done
                    [ "$state" = "healthy" ]
                    curl -fsS -o /dev/null -w "HTTP %{http_code}\\n" http://host.docker.internal:5000/
                '''
            }
        }
    }

    post {
        always {
            junit testResults: 'reports/*.xml', allowEmptyResults: true
            sh 'docker rm -f portal-test-run-$BUILD_NUMBER portal-test-compose-$BUILD_NUMBER || true'
            sh 'docker logout || true'
        }
    }
}
