pipeline{
    agent any
    
    stages{
        stage('Clone the repo')
        {
            steps{
                git 'https://github.com/Sonal0409/Jenkins-python-Docker-demo.git'
            }
        }
        stage('Build Dockerfile'){
            steps{
               sh 'docker build -t myimagepython:$BUILD_NUMBER .'
               withCredentials([string(credentialsId: 'DOCKER_HUB_PASWD_secret', variable: 'DOCKER_HUB_PASSWD')]) {
                       sh 'docker login -u sonal04 -p ${DOCKER_HUB_PASSWD}'
                }
                sh 'docker tag myimagepython:$BUILD_NUMBER sonal04/myimagepython:$BUILD_NUMBER'
                sh 'docker push sonal04/myimagepython:$BUILD_NUMBER'
            }
        }
         stage('Deploy Python Code'){
            steps{
               sh 'docker rm -f $(docker ps -aq)'
               sh 'docker run -d -p 8989:8080 myimagepython:$BUILD_NUMBER'
            }
        }
    }
}
