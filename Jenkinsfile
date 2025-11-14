pipeline {
    agent any
    
    tools {
        maven 'maven3'
    }
    environment {
        userName = 'deepthinker07'
        imgName = 'bgimg_prod'
    }
    stages {  
        stage ('cleanWs') {
            steps {
                cleanWs()
            }
        }
        stage ('git checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/sathish0795smart-create/game.git'
            }
        }    
 
        stage('Compile') {
            steps {
            sh 'mvn compile'
            }
        }
        
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn package'
            }
        }
        stage ('docker image build') {
            steps {
                   sh 'docker build -t $userName/$imgName .'
        }
    }
 }
}
