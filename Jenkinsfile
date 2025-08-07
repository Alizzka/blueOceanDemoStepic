pipeline {
  agent any
  stages {
    stage('checkoutGit') {
      steps {
        git(url: 'https://github.com/elestopadov/jenkins-pipe-example.git', branch: 'main')
      }
    }

    stage('Build') {
      steps {
        echo 'This is build'
      }
    }

    stage('Deploy_to_Dev_1') {
      parallel {
        stage('Deploy_to_Dev_1') {
          steps {
            sleep 30
            echo 'Finished'
          }
        }

        stage('Deploy_to_Dev_2') {
          steps {
            sleep 50
            echo 'Completed'
          }
        }

      }
    }

    stage('Test') {
      steps {
        echo 'Testing.....'
      }
    }

  }
}