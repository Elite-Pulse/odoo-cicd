pipeline {
    agent any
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
                sh 'curl ...'
            }
        }
    }
}
