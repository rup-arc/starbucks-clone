pipeline {
    agent any

    tools {
        jdk 'jdk'
        nodejs 'node18'
    }

    environment {
        SCANNER_HOME = "${tool 'sonar-scanner'}"
    }

    stages {

        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout from Git') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-token',
                    url: 'https://github.com/rup-arc/starbucks-clone.git'
            }
        }

       //stage('SonarQube Analysis') {
            //steps {
              //  withSonarQubeEnv('SonarQube') {
                    //sh """
                    //  ${SCANNER_HOME}/bin/sonar-scanner \
                    //  -Dsonar.projectName=starbucks \
                    //  -Dsonar.projectKey=starbucks \
                     // -Dsonar.sources=.
                  //  """
               // }
           // }
      //  }

        //stage('Quality Gate') {
          //  steps {
            //    script {
              //      waitForQualityGate abortPipeline: true, credentialsId: 'Sonar-token'
                //}
            //}
        //}

        stage('Verify Node Version') {
            steps {
                sh 'node -v && npm -v'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('TRIVY FS SCAN') {
            steps {
                sh 'trivy fs . > trivyfs.txt'
            }
        }

        stage('Docker Build & Push') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'docker', toolName: 'docker') {
                        sh 'docker build -t starbucks .'
                        sh 'docker tag starbucks iamrupam/starbucks:latest'
                        sh 'docker push iamrupam/starbucks:latest'
                    }
                }
            }
        }

        stage('TRIVY Image Scan') {
            steps {
                sh 'trivy image iamrupam/starbucks:latest > trivyimage.txt'
            }
        }

        stage('App Deploy to Docker Container') {
            steps {
                sh '''
                  docker rm -f starbucks || true
                  docker run -d --name starbucks -p 3000:3000 iamrupam/starbucks:latest
                '''
            }
        }
    }

    post {
        always {
            script {
                def buildStatus = currentBuild.currentResult
                def buildUser = currentBuild.getBuildCauses('hudson.model.Cause$UserIdCause')[0]?.userId ?: 'Github User'

                emailext (
                    subject: "Pipeline ${buildStatus}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                    body: """
                        <p>This is a Jenkins Starbucks CI/CD pipeline status.</p>
                        <p>Project: ${env.JOB_NAME}</p>
                        <p>Build Number: ${env.BUILD_NUMBER}</p>
                        <p>Build Status: ${buildStatus}</p>
                        <p>Started by: ${buildUser}</p>
                        <p>Build URL: <a href="${env.BUILD_URL}">${env.BUILD_URL}</a></p>
                    """,
                    to: 'iamrupam333@gmail.com',
                    mimeType: 'text/html',
                    attachmentsPattern: 'trivyfs.txt,trivyimage.txt'
                )
            }
        }
    }
}
