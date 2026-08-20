pipeline {
  agent any
  stages {
    stage('commit') {
      steps {
        sh'javac HelloWorld.java'
      }
    }
    stage('Run') {
      steps {
        sh 'java HelloWorld'
      }
    }
  }
}
