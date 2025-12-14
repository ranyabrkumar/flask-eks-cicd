pipeline {
  agent any
  environment {
    AWS_REGION = 'us-west-2'
    ECR_REPO = 'flask-app'
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Test') {
      steps { sh 'pytest app/test_app.py' }
    }
    stage('Build Docker Image') {
      steps { sh 'docker build -t $ECR_REPO:latest -f docker/Dockerfile .' }
    }
    stage('Push to ECR') {
      steps {
        sh '''
        aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.$AWS_REGION.amazonaws.com
        docker tag $ECR_REPO:latest <AWS_ACCOUNT_ID>.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPO:latest
        docker push <AWS_ACCOUNT_ID>.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPO:latest
        '''
      }
    }
    stage('Deploy to EKS') {
      steps { sh 'kubectl apply -f k8s/' }
    }
  }
}
