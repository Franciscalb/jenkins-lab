pipeline {
    agent any

    // 1. Paramètres saisis par l'utilisateur au lancement
    parameters {
        choice(name: 'ENV_CIBLE', choices: ['dev', 'staging', 'prod'], description: 'Environnement de déploiement')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Lancer la phase de tests ?')
    }

    environment {
        APP_NAME = 'mon-super-service'
    }

    stages {
        stage('Récupération') {
            steps {
                echo "Code récupéré pour ${env.APP_NAME} (cible : ${params.ENV_CIBLE})"
            }
        }

        stage('Test') {
            // 2. Condition : ne s'exécute que si la case RUN_TESTS est cochée
            when {
                expression { return params.RUN_TESTS == true }
            }
            steps {
                echo 'Exécution des tests...'
                sh 'echo "Tests OK pour ${ENV_CIBLE}"'
            }
        }

        stage('Déploiement') {
            steps {
                echo "Déploiement de ${env.APP_NAME} vers ${params.ENV_CIBLE} réussi !"
            }
        }
    }

    post {
        success {
            echo "SUCCÈS sur ${params.ENV_CIBLE} (build #${env.BUILD_NUMBER})."
        }
        failure {
            echo "ALERTE : échec sur ${params.ENV_CIBLE} !"
        }
    }
}
