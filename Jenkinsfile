
pipeline {
    agent any

    environment {
        APP_PORT = '80'
    }

    stages {
        stage('Show commit') {
            steps {
                sh 'git log -1 --oneline'
                sh 'ls'
            }
        }

        stage('Build image') {
            steps {
                sh 'DOCKER_BUILDKIT=1 docker build --secret id=supabase_env,src=/opt/habitflow/.env.production -t habitflow:${BUILD_NUMBER} .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker rm -f habitflow-test || true'
                sh 'docker run -d --name habitflow-test -p 8097:80 habitflow:${BUILD_NUMBER}'
                sh 'for i in 1 2 3 4 5 6 7 8 9 10; do curl -sf http://localhost:8097 > /dev/null && exit 0; sleep 3; done; exit 1'
                echo 'Test passed: HabitFlow answered on port 8097'
            }

            post {
                always {
                    sh 'docker logs habitflow-test || true'
                    sh 'docker rm -f habitflow-test || true'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f habitflow-live || true'
                sh 'docker run -d --name habitflow-live -p 8098:80 habitflow:${BUILD_NUMBER}'
                echo 'Deployed HabitFlow on port 8098'
            }
        }
    }

    post {
        success {
            echo 'Release done. HabitFlow is live.'
        }

        failure {
            echo 'Release FAILED. Look for the red stage.'
        }
    }
}
