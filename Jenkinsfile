pipeline {
    agent any
    
    tools {
        maven 'maven3'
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
    }
}
