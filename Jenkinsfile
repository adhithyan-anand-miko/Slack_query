pipeline {
  agent any

  options {
    timestamps()
    ansiColor('xterm')
    disableConcurrentBuilds()
  }

  parameters {
    string(name: 'IMAGE_REPOSITORY', defaultValue: 'your-docker-user/email-verify-engine', description: 'Docker repository name (e.g. org/app).')
    string(name: 'IMAGE_TAG', defaultValue: '', description: 'Optional tag override. Defaults to the Jenkins build number.')
    string(name: 'REGISTRY_URL', defaultValue: 'docker.io', description: 'Docker registry host (e.g. docker.io, ghcr.io).')
    booleanParam(name: 'PUSH_IMAGE', defaultValue: false, description: 'Push the image to the registry after a successful build.')
    string(name: 'DOCKER_CREDENTIALS_ID', defaultValue: 'docker-registry', description: 'Jenkins credentials ID containing the registry username/password.')
  }

  environment {
    NODE_ENV = 'production'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Install dependencies') {
      steps {
        sh 'node -v'
        sh 'npm -v'
        sh 'npm ci'
      }
    }

    stage('Static checks') {
      steps {
        sh 'npm run check'
      }
    }

    stage('Build artifacts') {
      steps {
        sh 'npm run build'
      }
    }

    stage('Docker build') {
      steps {
        script {
          env.EFFECTIVE_IMAGE_TAG = params.IMAGE_TAG?.trim() ? params.IMAGE_TAG.trim() : env.BUILD_NUMBER
          env.IMAGE_REF = "${params.IMAGE_REPOSITORY}:${env.EFFECTIVE_IMAGE_TAG}"
        }
        sh 'docker build -t ${IMAGE_REF} .'
      }
    }

    stage('Docker push') {
      when {
        expression { return params.PUSH_IMAGE }
      }
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: params.DOCKER_CREDENTIALS_ID,
            usernameVariable: 'REGISTRY_USER',
            passwordVariable: 'REGISTRY_PASS'
          )
        ]) {
          sh '''
            echo "$REGISTRY_PASS" | docker login ${REGISTRY_URL} --username "$REGISTRY_USER" --password-stdin
            docker tag ${IMAGE_REF} ${REGISTRY_URL}/${IMAGE_REF}
            docker push ${REGISTRY_URL}/${IMAGE_REF}
          '''
        }
      }
    }
  }

  post {
    success {
      echo "Build ${env.BUILD_NUMBER} completed successfully. Image: ${params.REGISTRY_URL}/${env.IMAGE_REF}"
    }
    always {
      cleanWs(cleanWhenNotBuilt: false)
    }
  }
}
