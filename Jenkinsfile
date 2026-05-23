pipeline {
    agent any // Wir nutzen das System direkt, statt Docker-im-Docker

    environment {
        APP_PORT = '5556'
        GITHUB_REPO = 'https://github.com/54Berkay54/DEZSYS_JENKINS_HELLOSPENCER'
    }

    stages {
        stage('Pre-Build Cleanup') {
            steps {
                sh 'pkill -f "python3 src/hello.py" || true'
            }
        }
        stage('Checkout') {
            steps {
                cleanWs()
                git branch: 'main', url: "${GITHUB_REPO}"
            }
        }
        stage('Build') {
                    steps {
                        sh '''
                            # Pakete installieren
                            python3 -m pip install flask requests pytest --break-system-packages

                            # count.txt sicherheitshalber mit einer 0 füllen (Überschreiben!)
                            echo "0" > count.txt

                            # Rechte vergeben
                            chmod 666 count.txt
                        '''
                    }
                }
        stage('Test') {
            steps {
                sh 'python3 -m pytest tests/test_hello.py -v'
            }
        }
        stage('Run') {
            steps {
                sh '''
                    # App im Hintergrund starten
                    nohup python3 src/hello.py > app.log 2>&1 &
                    sleep 5
                    curl http://localhost:5556/api/hello
                '''
            }
        }
    }
    post {
        always {
            sh 'pkill -f "python3 src/hello.py" || true'
        }
    }
}