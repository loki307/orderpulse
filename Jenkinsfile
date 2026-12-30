pipeline {
    agent any

    stages {
        stage('Test Backend') {
            steps {
                dir('backend') {
                    sh '''
                        python3 -m venv venv
                        . venv/bin/activate
                        pip install -r requirements.txt -r requirements-dev.txt
                        pytest -v
                    '''
                }
            }
        }

        stage('Build Backend Image') {
            steps {
                sh 'docker build -t orderpulse-api:${BUILD_NUMBER} ./backend'
            }
        }
    }
        stage('Security Scan') {
            steps {
                sh 'docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.69.3 image --severity HIGH,CRITICAL --exit-code 0 orderpulse-api:${BUILD_NUMBER}'
            }
        }
    post {
        success { echo 'Pipeline success' }
        failure { echo 'Pipeline failed' }
    }
}
