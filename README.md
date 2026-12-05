# 🛡️ Pipeline DevSecOps End-to-End : Jenkins, SonarQube, Trivy, Argo CD & Grafana

Ce projet implémente une chaîne **DevSecOps et GitOps complète** intégrant la sécurité dès les premières étapes du développement (*Shift-Left Security*), un déploiement continu automatisé sur **Kubernetes**, ainsi que la supervision en temps réel du cluster avec **Prometheus & Grafana**.

---

## 🏗️ Architecture du Projet

```text
[Développeur] ──(git push)──▶ [GitHub Repo]
                                   │
                                   ▼
                          [Jenkins CI/CD Pipeline]
                           ├── 1. Git Checkout
                           ├── 2. Audit des dépendances (OWASP / Trivy Vuln)
                           ├── 3. Analyse statique du code (SonarQube SAST)
                           ├── 4. Scan de sécurité du code source (Trivy FS)
                           ├── 5. Docker Build & Push ──▶ [GitHub Container Registry (GHCR)]
                           ├── 6. Scan de sécurité de l'image (Trivy Image)
                           └── 7. Mise à jour GitOps du manifeste K8s (git push)
                                   │
                                   ▼
                       [Argo CD sur Kubernetes (CD)]
                        ├── Détection automatique des changements (k8s/)
                        ├── Synchronisation continue (Auto-Sync & Self-Heal)
                        └── Déploiement en Haute Disponibilité (2 répliques)
                                   │
                                   ▼
                    [Observabilité : Prometheus & Grafana]
                     └── Collecte des métriques CPU/RAM & Tableaux de bord
```

---

## 🛠️ Stack Technique

* **Orchestrateur CI/CD :** Jenkins (Pipeline déclaratif `Jenkinsfile`)
* **Sécurité & Qualité (*Shift-Left Security*) :**
  * **SonarQube :** Analyse statique de la qualité du code (SAST), détection de dettes techniques et secrets exposés.
  * **Trivy & OWASP :** Audit des dépendances, scan du système de fichiers (*Filesystem*) et détection des vulnérabilités CVE sur les images Docker.
* **Conteneurisation & Registre :** Docker (`nginx:alpine`) & GitHub Container Registry (`ghcr.io`)
* **Déploiement Continu (GitOps) :** Argo CD sur Kubernetes (Minikube)
* **Monitoring & Observabilité :** Prometheus & Grafana (`kube-prometheus-stack` via Helm)

---

## 🔄 Détail des 7 Étapes du Pipeline (`Jenkinsfile`)

1. **Git Checkout :** Récupération automatique du code source depuis la branche `main` de GitHub.
2. **OWASP Dependency-Check :** Vérification des failles connues (CVE) dans les bibliothèques et dépendances du projet.
3. **SonarQube Code Analysis :** Envoi des métriques vers le serveur SonarQube via `sonar-scanner-cli` pour valider la qualité et la sécurité du code.
4. **Trivy Filesystem Scan :** Analyse approfondie de l'arborescence du projet avant la construction de l'image.
5. **Docker Build & Push :** Construction d'une image légère taguée dynamiquement (`v1.0.${BUILD_NUMBER}`) et publication sécurisée sur `ghcr.io`.
6. **Trivy Image Scan :** Audit de sécurité de l'image Docker construite avant tout déploiement en environnement cible.
7. **CD GitOps Update :** Mise à jour automatique du tag de l'image dans `k8s/deployment.yaml` et `git push` vers GitHub (`[skip ci]`), déclenchant immédiatement le déploiement par **Argo CD**.

---

## 📁 Structure du Dépôt

```text
.
├── k8s/
│   └── deployment.yaml     # Manifestes Kubernetes (Deployment 2 répliques + Service NodePort)
├── Dockerfile              # Image applicative basée sur nginx:alpine
├── Jenkinsfile             # Pipeline DevSecOps complet en 7 étapes
├── index.html              # Application web déployée
└── README.md               # Documentation de l'architecture
```

---

## 👨‍💻 Auteur

**Maurel** — Ingénieur DevOps / Intégrateur Infonuagique
