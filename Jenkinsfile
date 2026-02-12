pipeline {
  agent any
  stages {
    stage('Plan') {
      steps {
        echo 'This is a plan for the req'
      }
    }

    stage('Code') {
      steps {
        echo 'to develop the code'
      }
    }

    stage('Build') {
      steps {
        echo 'To build the code'
      }
    }

    stage('Stage') {
      parallel {
        stage('Stage') {
          steps {
            echo 'To stage the code'
          }
        }

        stage('Test') {
          steps {
            echo 'To test the code'
          }
        }

        stage('Deploy') {
          steps {
            echo 'To deploy the code'
          }
        }

        stage('Operate') {
          steps {
            echo 'To operate the application'
          }
        }

      }
    }

  }
}