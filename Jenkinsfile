pipeline {
 agent any 
 tools {
 maven 'maventest'
 }
stages {
   stage('Checkout'){
     steps{
  git branch:'master', url:"https://github.com/vibhag2005/guava.git"
  }
 }
 stage('Build') {
  steps {
   sh 'mvn clean package'
   }
  }
 stage('Test') {
 steps {
  sh 'mvn test'
  }
 }
 stage('Run Application') {
 steps {
  sh 'mvn exec:java -Dexec.mainClass="com.example.App" '
  }
 }
 }
 post{
  success{
   echo 'build successfull'
   }
  failure{
  echo 'failed'
  }
  }
   }
