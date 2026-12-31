pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    environment {
        DB_PASSWORD = credentials('odoo-db-password')
    }
    stages {
        stage('Validate') {
            steps { sh 'docker compose -p odoo config -q' }
        }
        stage('Init database') {
            steps { sh 'docker compose -p odoo run --rm odoo odoo -d odoo -i base --stop-after-init' }
        }
        stage('Deploy') {
            steps { sh 'docker compose -p odoo up -d' }
        }
        stage('Health check') {
            steps {
                sh 'curl -fsS --retry 30 --retry-delay 5 --retry-all-errors http://localhost:8069/web/health'
            }
        }
    }
}
