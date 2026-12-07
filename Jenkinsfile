pipeline {
    agent any

    tools {
           jdk 'JDK-17'
           maven 'Maven-3.9'
           }

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out successfully'
                sh 'ls -la'
            }
        }
        stage('Verify Tools') {
           steps{
                sh 'java -version'
                sh 'mvn -version'
                sh 'which java'
                sh 'which mvn'
           }
        }
        stage('Build Order Service') {
           steps{
               dir('order-service'){
                   sh 'mvn clean package'
              }
           }
          }
        stage('Build Product Service') {
                   steps{
                       dir('product-service'){
                           sh 'mvn clean package'
                      }
                   }
                  }
        stage('Build Payment Service') {
                   steps{
                       dir('payment-service'){
                           sh 'mvn clean package'
                      }
                   }
                  }
        stage('Build User Service') {
                   steps{
                       dir('user-service'){
                           sh 'mvn clean package'
                      }
                   }
                  }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }
    }
}
