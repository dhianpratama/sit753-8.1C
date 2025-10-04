pipeline {
    agent any

    triggers {
        // Poll GitHub repository every 5 minutes to check for new commits
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Stage 1: Build'
                echo 'Building the project using Maven to compile and package source code.'
                echo 'Tool Example: Maven (mvn clean package)'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Stage 2: Unit and Integration Tests'
                echo 'Running automated tests to verify code correctness and module interaction.'
                echo 'Tool Example: JUnit, Mocha, Jest, or NUnit.'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Stage 3: Code Analysis'
                echo 'Performing static code analysis to ensure code quality and compliance with coding standards.'
                echo 'Tool Example: SonarQube or ESLint.'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Stage 4: Security Scan'
                echo 'Running security scan to identify vulnerabilities in source code or dependencies.'
                echo 'Tool Example: Snyk, OWASP Dependency Check, or Trivy.'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Stage 5: Deploy to Staging'
                echo 'Deploying the built application to a staging environment for further testing.'
                echo 'Tool Example: Docker or AWS EC2 instance for staging.'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Stage 6: Integration Tests on Staging'
                echo 'Running system and integration tests in the staging environment to validate real-world performance.'
                echo 'Tool Example: Selenium or Cypress.'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Stage 7: Deploy to Production'
                echo 'Deploying the application to the production environment after all prior checks pass.'
                echo 'Tool Example: AWS CodeDeploy, Jenkins Deploy Plugin, or Kubernetes.'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed.'
        }
    }
}
