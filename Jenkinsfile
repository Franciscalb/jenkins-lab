pipeline {
    agent any

    // Active les couleurs ANSI dans la Console Output (nécessite le plugin AnsiColor)
    options {
        ansiColor('xterm')
    }

    // Paramètres saisis au lancement (Build with Parameters)
    parameters {
        choice(
            name: 'ENV_CIBLE',
            choices: ['dev', 'staging', 'prod'],
            description: 'Environnement cible pour le déploiement'
        )
        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Lancer la phase de tests ?'
        )
    }

    environment {
        APP_NAME = 'mon-super-service'
    }

    stages {
        stage('Récupération') {
            steps {
                sh """
                    echo -e "\\033[34m[INFO]\\033[0m Récupération du code pour ${APP_NAME} (cible : ${params.ENV_CIBLE})"
                """
            }
        }

        stage('Test') {
            when {
                expression { return params.RUN_TESTS == true }
            }
            steps {
                sh """
                    echo -e "\\033[34m[INFO]\\033[0m Exécution des vérifications sur ${params.ENV_CIBLE}..."
                    echo -e "\\033[32m[OK]\\033[0m Tests validés avec succès."
                """
            }
        }

        stage('Déploiement') {
            steps {
                sh """
                    echo -e "\\033[34m[INFO]\\033[0m Déploiement de ${APP_NAME} vers ${params.ENV_CIBLE}..."
                    echo -e "\\033[32m[SUCCÈS]\\033[0m Application déployée sur ${params.ENV_CIBLE} !"
                """
            }
        }
    }

    post {
        success {
            sh """
                echo -e "\\033[32m[BILAN]\\033[0m Pipeline #${BUILD_NUMBER} terminé avec succès sur ${params.ENV_CIBLE}."
            """
        }
        failure {
            sh """
                echo -e "\\033[31m[ALERTE]\\033[0m Échec du pipeline #${BUILD_NUMBER} sur ${params.ENV_CIBLE} ! Vérifier les logs."
            """
        }
    }
}
