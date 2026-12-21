pipeline {
  agent any
  environment {
    IMAGE              = 'hhassan645/spring-boot-app'
    BUCKET             = 'devsecops-trivy-reports-shah645-090291138543-us-east-2-an'
    AWS_DEFAULT_REGION = 'us-east-2'
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build & JUnit Test') {
      steps { sh 'mvn -B clean install' }
      post { always { junit allowEmptyResults: true, testResults: 'target/surefire-reports/**/*.xml' } }
    }
    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('SonarQube-server') {
          sh 'mvn -B clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=devsecops-project-key -Dsonar.host.url=$SONAR_HOST_URL -Dsonar.login=$SONAR_AUTH_TOKEN'
        }
      }
    }
    stage('Quality Gate') {
      steps { timeout(time: 10, unit: 'MINUTES') { waitForQualityGate abortPipeline: true } }
    }
    stage('Docker Build') {
      steps { sh 'docker build -t $IMAGE:v1.$BUILD_ID -t $IMAGE:latest .' }
    }
    stage('Trivy Image Scan') {
      steps {
        sh 'trivy image --ignorefile .trivyignore --format template --template "@/opt/trivy/html.tpl" -o report.html $IMAGE:v1.$BUILD_ID'
      }
    }
    stage('Upload Report to S3') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'aws-s3',
            usernameVariable: 'AWS_ACCESS_KEY_ID', passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
          sh 'aws s3 cp report.html s3://$BUCKET/build-$BUILD_ID/report.html'
        }
      }
    }
    stage('Trivy Gate') {
      steps { sh 'trivy image --exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed --ignorefile .trivyignore $IMAGE:v1.$BUILD_ID' }
    }
    stage('Docker Push') {
      steps {
        withVault(
          configuration: [vaultUrl: 'http://vault:8200', vaultCredentialId: 'vault-approle', skipSslVerification: true],
          vaultSecrets: [[path: 'secrets/creds/docker', engineVersion: 1, secretValues: [
            [envVar: 'DOCKER_USER', vaultKey: 'username'],
            [envVar: 'DOCKER_PASS', vaultKey: 'password']]]]
        ) {
          sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
          sh 'docker push $IMAGE:v1.$BUILD_ID && docker push $IMAGE:latest'
        }
      }
    }
    stage('Deploy to Kubernetes') {
      steps {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
          sh '''
            sed -i "s|image: .*|image: $IMAGE:v1.$BUILD_ID|" spring-boot-deployment.yaml
            kubectl apply -f spring-boot-deployment.yaml
            kubectl rollout status deployment --timeout=120s
          '''
        }
      }
    }
  }
  post {
    always {
      slackSend(channel: '#devops',
                color: currentBuild.currentResult == 'SUCCESS' ? 'good' : 'danger',
                message: "Job: ${env.JOB_NAME}\nBuild: #${env.BUILD_ID}\nStatus: *${currentBuild.currentResult}*\nURL: ${env.BUILD_URL}")
    }
  }
}
