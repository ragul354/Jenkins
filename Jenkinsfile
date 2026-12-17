
pipeline {
    agent any
    tools {
       jdk 'JDK21'
    }
    stages {
        stage('checking the java version') {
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
        stage('mvn version checking') {
            steps {
                sh 'mvn -version'
            }
        }

        stage('run the python code') {
            steps {
                sh 'python test.py'
            }
        }

        stage('Finish') {
            steps {
                echo 'Jenkins pipeline completed!'
            }
        }
	stage('The End'){
	    steps {
		echo 'The End'
	    }
	}
	stage('finel'){
	    steps {
	        echo 'buzz...'
	    }
	}
    }
}

