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
    triggers {
    // Vérifie GitHub toutes les 2 minutes (syntaxe cron Jenkins)
    pollSCM('H/2 * * * *')
}

    environment {
        APP_NAME = 'mon-super-service'
    }

    stages {
        stage('Récupération') {
            steps {
                sh """
                    printf "\\033[34m[INFO]\\033[0m Récupération du code pour ${APP_NAME} (cible : ${params.ENV_CIBLE})\\n"
                """
            }
        }

                stage('Test') {
            when {
                expression { return params.RUN_TESTS == true }
            }
            steps {
                sh """
                    printf "\\033[34m[INFO]\\033[0m Exécution des vérifications sur ${params.ENV_CIBLE}...\\n"
                    printf "\\033[33m[WARNING]\\033[0m Attention : test de lenteur détecté sur ${params.ENV_CIBLE}.\\n"
                    printf "\\033[31m[ERROR]\\033[0m Simulation d'une erreur dans les logs pour test.\\n"
                    printf "\\033[32m[OK]\\033[0m Tests validés avec succès.\\n"
                """
            }
        }

                stage('Déploiement') {
            steps {
                sh """
                    printf "\\033[34m[INFO]\\033[0m Déploiement de ${APP_NAME} sur Kubernetes (cible : ${params.ENV_CIBLE})...\\n"
                    kubectl apply -f k8s/app-demo.yaml
                    kubectl rollout status deployment/jenkins-demo-app --timeout=60s
                    printf "\\033[32m[SUCCÈS]\\033[0m Application déployée sur Kubernetes !\\n"
                """
            }
        }
    }

    post {
        success {
            sh """
                printf "\\033[32m[BILAN]\\033[0m Pipeline #${BUILD_NUMBER} terminé avec succès sur ${params.ENV_CIBLE}.\\n"
            """
        }
        failure {
            sh """
                printf "\\033[31m[ALERTE]\\033[0m Échec du pipeline #${BUILD_NUMBER} sur ${params.ENV_CIBLE} ! Vérifier les logs.\\n"
            """
        }
        always {
            logParser(
                projectRulePath: 'regles-logs.txt', // Remplace par le nom exact de ton fichier sur GitHub
                useProjectRule: true,
                failBuildOnError: false,
                unstableOnWarning: false
            )
        }
    }
}
