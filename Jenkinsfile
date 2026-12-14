pipeline {
    agent any

    stages {
        stage('Build')
            steps {
                bat '"C:\\Users\\chris\\Desktop\\src\\my_pipeline\\bash.exe" build.sh'
            }
    }

        stage('Test') {
            steps {
                bat '"C:\\Users\\chris\\Desktop\\src\\my_pipeline\\bash.exe" test.sh'
            }
        }

        stage('Deploy') {
            steps {
                bat '"C:\\Users\\chris\\Desktop\\src\\my_pipeline\\bash.exe" deploy.sh'
            }
        }
    }    
}