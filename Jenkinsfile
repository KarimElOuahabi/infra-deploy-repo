pipeline {
  agent none
  options { disableConcurrentBuilds() }
  stages {
    stage('Publication coordonnée') {
      parallel {
        stage('Frontend') {
          steps { build job: 'relais-frontend', wait: true, propagate: true,
            parameters: [string(name: 'RELEASE', value: "release-tp-${env.BUILD_NUMBER}")] }
        }
        stage('Backend') {
          steps { build job: 'relais-backend', wait: true, propagate: true,
            parameters: [string(name: 'RELEASE', value: "release-tp-${env.BUILD_NUMBER}")] }
        }
      }
    }
    stage('Déploiement et contrôle') {
      agent { label 'docker-deploy' }
      environment { RELEASE = "release-tp-${env.BUILD_NUMBER}" }
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'HUB', passwordVariable: 'TOKEN'),
                          string(credentialsId: 'relais-db', variable: 'DB_PASSWORD')]) {
          sh '''
            set -eu
            set +x
            docker compose config -q
            docker compose pull
            docker compose up -d --wait --wait-timeout 150
            curl -fsS http://127.0.0.1:8181/api/health
            curl -fsS http://127.0.0.1:8181/api/tasks
            docker compose ps > services.txt
            docker compose config --images > images.txt
          '''
        }
        archiveArtifacts artifacts: 'images.txt,services.txt', fingerprint: true
      }
    }
  }
}
