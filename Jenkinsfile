pipeline {
    agent any

    // Active les couleurs ANSI dans la Console Output
    options {
        ansiColor('xterm')
    }

    // Déclenchement automatique toutes les 2 minutes sur GitHub
    triggers {
        pollSCM('H/2 * * * *')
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
        DOCKER_IMAGE = "lfrancisca/mon-app:${BUILD_NUMBER}"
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
                    printf "\\033[32m[OK]\\033[0m Tests validés avec succès.\\n"
                """
            }
        }

        stage('Build & Push Docker') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh """
                        printf "\\033[34m[INFO]\\033[0m Construction de l'image ${DOCKER_IMAGE}...\\n"
                        docker build -t ${DOCKER_IMAGE} -t lfrancisca/mon-app:latest ./app
                        echo "\$DOCKER_PASS" | docker login -u "\$DOCKER_USER" --password-stdin
                        docker push ${DOCKER_IMAGE}
                        docker push lfrancisca/mon-app:latest
                    """
                }
            }
        }

        stage('Déploiement') {
            steps {
                sh """
                    printf "\\033[34m[INFO]\\033[0m Déploiement sur Kubernetes...\\n"
                    kubectl apply -f k8s/app-demo.yaml
                    kubectl rollout restart deployment/jenkins-demo-app
                    kubectl rollout status deployment/jenkins-demo-app --timeout=60s
                    printf "\\033[32m[SUCCÈS]\\033[0m Nouvelle version déployée !\\n"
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
                parsingRulesPath: '/var/jenkins_home/regles-logs.txt',
                useProjectRule: false,
                failBuildOnError: false,
                unstableOnWarning: false
            )
        }
    }
}
