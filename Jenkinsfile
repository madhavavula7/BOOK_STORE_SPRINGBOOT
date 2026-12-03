pipeline {
  agent any
  options { timeout(time: 20, unit: 'MINUTES') }

  stages {
    stage('Build image') {
      steps {
        sh 'docker build -t bookstore-backend:latest .'
      }
    }
    stage('Deploy') {
      steps {
        sh 'docker compose -f /opt/bookstore/docker-compose.yml up -d --no-deps --force-recreate backend'
      }
    }
    stage('Health check') {
      steps {
        sh '''
          for i in $(seq 1 30); do
            if docker compose -f /opt/bookstore/docker-compose.yml logs --tail=50 backend | grep -q "Started BookStoreApplication"; then
              echo "Backend is up"; exit 0
            fi
            sleep 5
          done
          echo "Backend did not start"; exit 1
        '''
      }
    }
  }
}
