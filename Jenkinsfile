pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat '"C:\\Program Files\\Git\\bin\\bash.exe" build.sh'
            }
        }

        stage('Test') {
            steps {
                bat '"C:\\Program Files\\Git\\bin\\bash.exe" test.sh'
            }
        }

        stage('Deploy') {
            steps {
                bat '"C:\\Program Files\\Git\\bin\\bash.exe" deploy.sh'
            }
        }
    }
}
