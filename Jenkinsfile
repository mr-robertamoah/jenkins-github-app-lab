pipeline {
    agent any
    stages {
        stage('Hello') {
            steps {
                echo "Build triggered from branch: ${env.BRANCH_NAME ?: 'main'}"
                sh 'echo "Repo cloned successfully"'
            }
        }
    }
}