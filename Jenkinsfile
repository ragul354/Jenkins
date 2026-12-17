```groovy
pipeline {
    agent any

    tools {
        jdk 'JDK21'
    }

    stages {
        stage('Checking Java Version') {
            steps {
                sh 'java -version'
            }
        }

        stage('Checking Java and Maven') {
            steps {
                sh '''
                    echo "JAVA_HOME=$JAVA_HOME"
                    java -version
                    mvn -version
                '''
            }
        }

        stage('Maven Version Checking') {
            steps {
                sh 'mvn -version'
            }
        }

        stage('Run Python Code') {
            steps {
                sh 'python3 test.py'
            }
        }

        stage('Finish') {
            steps {
                echo 'Jenkins pipeline completed!'
            }
        }

        stage('The End') {
            steps {
                echo 'The End'
            }
        }

        stage('Final') {
            steps {
                echo 'Buzz...'
            }
        }
    }
}
```
