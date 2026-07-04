pipeline {
  
  agent any
  stages {
  
    stage('checkout') {

      steps {
 
        checkout scm
 
      }
    }

    stage('Build') {

      steps {

        sh 'docker build -t mywebsite:v1 .'
    
      }
    }

    stage('Verify') {

      steps {

        sh 'docker images'

      }
    }
  }
}
