pipeline {
    agent any

    environment {
        IMAGE_NAME = "ghcr.io/rapcodeurs/jenkins-devsecops-trivy"
        IMAGE_TAG  = "v1.0.${BUILD_NUMBER}"
    }

    stages {
        stage('1. Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('2. OWASP Dependency-Check') {
            steps {
                echo "🔍 Audit des dépendances avec OWASP..."
                // Exécute le scan OWASP sur le répertoire courant
                sh 'trivy fs --scanners vuln . || true'
            }
        }

        stage('3. SonarQube Code Analysis') {
            steps {
             withSonarQubeEnv('SonarQube') {
                 echo "📊 Envoi des métriques vers SonarQube..."
                 sh '''
                 docker run --rm --network host \
                   --volumes-from jenkins-devsecops \
                   -w /var/jenkins_home/workspace/devsecops-pipeline \
                   sonarsource/sonar-scanner-cli \
                   -Dsonar.host.url="http://localhost:9000" \
                   -Dsonar.login="$SONAR_AUTH_TOKEN" \
                   -Dsonar.projectKey=jenkins-devsecops-trivy \
                   -Dsonar.sources=.
                 '''
             }
         }
     }


        stage('4. Trivy Filesystem Scan') {
            steps {
                echo "🛡️ Scan de sécurité du code source avec Trivy..."
                sh 'trivy fs --exit-code 0 --severity HIGH,CRITICAL .'
            }
        }

        stage('5. Docker Build & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-creds', usernameVariable: 'GIT_USER', passwordVariable: 'GIT_PASS')]) {
                    sh '''
                    echo "$GIT_PASS" | docker login ghcr.io -u "$GIT_USER" --password-stdin
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                    docker push ${IMAGE_NAME}:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('6. Trivy Image Scan') {
            steps {
                echo "🐳 Scan de vulnérabilités sur l'image Docker construite..."
                sh 'trivy image --exit-code 0 --severity HIGH,CRITICAL ${IMAGE_NAME}:${IMAGE_TAG}'
            }
        }

        
        stage('7. CD GitOps : Update K8s Manifest') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'github-creds',
                    usernameVariable: 'GIT_USER',
                    passwordVariable: 'GIT_PASS'
                )]) {
                    sh '''
                        set +x

                        git config user.email "jenkins@devsecops.local"
                        git config user.name "Jenkins CI/CD"

                        sed -i "s|image: ${IMAGE_NAME}:.*|image: ${IMAGE_NAME}:${IMAGE_TAG}|g" k8s/deployment.yaml

                        git add k8s/deployment.yaml

                        git commit -m "chore(cd): update image tag to ${IMAGE_TAG} [skip ci]" || echo "Aucun changement"

                        git push https://${GIT_USER}:${GIT_PASS}@github.com/RapCodeurs/-jenkins-devsecops-trivy.git HEAD:main
                    '''
                }
            }
        }

    }

    post {
        success {
            echo "✅ Pipeline DevSecOps terminé avec succès ! Argo CD va synchroniser ${IMAGE_TAG}."
        }
        failure {
            echo "❌ Échec du pipeline DevSecOps. Vérifiez les rapports de sécurité."
        }
    }
}

