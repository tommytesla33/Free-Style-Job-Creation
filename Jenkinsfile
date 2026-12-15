pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Verify Environment') {
            steps {
                sh 'java -version'
                sh 'javac -version'
            }
        }

        stage('Compile') {
            steps {
                sh 'javac HelloWorld.java'
            }
        }

        stage('Run') {
            steps {
                sh 'java HelloWorld'
            }
        }
    }

    post {
        success {
            echo 'HelloWorld compiled and executed cleanly!'
        }
        failure {
            echo 'Build or execution failed. Check the stage logs above.'
        }
        always {
            sh 'rm -f *.class'
        }
    }
}
