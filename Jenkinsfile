pipeline {
  agent any
  stages {
    stage('commit') {
      steps {
        sh'javac Helloworld.java'
      }
    }
    stage('Run') {
      steps {
        sh 'java Helloworld'
      }
    }
  }
}
