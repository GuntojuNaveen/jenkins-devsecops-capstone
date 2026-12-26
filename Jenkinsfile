pipeline {
    agent {
        label 'stapp01'
    }
    environment {
    AWS_REGION = 'ap-south-1'
    AWS_ACCOUNT_ID = '300134865957'
    ECR_REPOSITORY = 'jenkins-devsecops-capstone'
    }

    options {
        timestamps()
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Tools') {
            steps {
                sh '''
                    echo "Checking Java"
                    java -version

                    echo "Checking Maven"
                    mvn -version

                    echo "Checking Docker"
                    docker --version
                '''
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'mvn test'
            }
        }
       stage('SonarQube Analysis') {
    steps {
        withSonarQubeEnv('SonarQube-Server') {
            sh '''
                mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                  -Dsonar.projectKey=jenkins-devsecops-capstone
            '''
        }
    }
}


      stage('Quality Gate') {
       steps {
        timeout(time: 10, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
        }
      }
     }

        stage('Docker Build') {
    steps {
        script {
            env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
        }

        sh '''
            docker build -t ${ECR_REPOSITORY}:${IMAGE_TAG} .
        '''
        }
        }
      stage('Trivy Scan') {
    steps {
        sh '''
            trivy image \
              --scanners vuln \
              --severity CRITICAL \
              --exit-code 1 \
              ${ECR_REPOSITORY}:${IMAGE_TAG}
        '''
    }
}
stage('Push to ECR') {
    when {
        allOf {
            branch 'main'
            not {
                changeRequest()
            }
        }
    }

    steps {
        sh '''
            aws ecr get-login-password \
              --region ${AWS_REGION} \
            | docker login \
              --username AWS \
              --password-stdin \
              ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com

            docker tag \
              ${ECR_REPOSITORY}:${IMAGE_TAG} \
              ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPOSITORY}:${IMAGE_TAG}

            docker push \
              ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPOSITORY}:${IMAGE_TAG}
        '''
    }
}
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed!'
        }
    }
}
