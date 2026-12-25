pipeline {
    agent any

    // Définition des variables globales pour tout le pipeline
    environment {
        APP_NAME = 'mon-super-service'
        ENV_CIBLE = 'staging'
    }

    stages {
        stage('Récupération') {
            steps {
                echo "Récupération du code pour ${env.APP_NAME} (cible : ${env.ENV_CIBLE})"
            }
        }

        stage('Test') {
            steps {
                echo 'Lancement des vérifications...'
                sh 'echo "Utilisateur courant : $(whoami)"'
                // Décommente la ligne ci-dessous pour simuler une panne :
                // sh 'exit 1'
            }
        }

        stage('Déploiement') {
            steps {
                echo "Déploiement de ${env.APP_NAME} vers ${env.ENV_CIBLE} réussi !"
            }
        }
    }

    post {
        success {
            echo "SUCCÈS : ${env.APP_NAME} est bien déployé sur ${env.ENV_CIBLE}."
        }
        failure {
            echo "ALERTE : Échec du pipeline pour ${env.APP_NAME} ! À vérifier."
        }
        always {
            echo "Nettoyage / Fin du build #${env.BUILD_NUMBER}."
        }
    }
}
