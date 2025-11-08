pipeline {
   // agent { label 'node-agent' }
   agent any
    stages {
        stage('Checkout') {
              steps {
                git branch: 'main', url: 'https://github.com/terra-git/test.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'cat README.md'
            }
        }
    }
}
