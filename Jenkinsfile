pipeline {
    agent any
    stages {
        stage('Build') {
            steps { echo 'Task: compile and package the code. Tool: Maven' }
        }
        stage('Unit and Integration Tests') {
            steps { echo 'Task: run unit and integration tests. Tool: JUnit' }
        }
        stage('Code Analysis') {
            steps { echo 'Task: check code against industry standards. Tool: SonarQube' }
        }
        stage('Security Scan') {
            steps { echo 'Task: scan for vulnerabilities. Tool: OWASP Dependency-Check' }
        }
        stage('Deploy to Staging') {
            steps { echo 'Task: deploy to an AWS EC2 staging server. Tool: AWS CodeDeploy' }
        }
        stage('Integration Tests on Staging') {
            steps { echo 'Task: test the application on staging. Tool: Selenium' }
        }
        stage('Deploy to Production') {
            steps { echo 'Task: deploy to an AWS EC2 production server. Tool: AWS CodeDeploy' }
        }
    }
}
