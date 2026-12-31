pipeline {

    agent {
        label 'paysmart-agent'
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                sh '''
                    echo "========== Repository Information =========="

                    echo "Branch: $BRANCH_NAME"
                    echo "Build Number: $BUILD_NUMBER"
                    echo "Workspace: $WORKSPACE"

                    git log -1 --oneline

                    echo "========== Available Microservices =========="

                    find . -maxdepth 2 -name pom.xml | sort
                '''
            }
        }
    }

    post {
        success {
            echo 'Source code checkout successful'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}