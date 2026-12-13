# Calculatrice cloud native : Kubernetes, RabbitMQ et Terraform

Projet du module Virtualisation et Cloud Computing, Polytech Dijon (Université de Bourgogne), en binôme : Darren Touopi et Marie Grâce Ntep.

## Résultat

- **Calculatrice asynchrone en microservices** : l'API dépose chaque calcul dans RabbitMQ, un worker Celery le traite, et l'identifiant renvoyé à l'utilisateur permet de lire le résultat.
- **Six services déployés sur le cluster Kubernetes de l'école** pendant le projet (Deployments, Services, Ingress), arrêtés depuis ; secrets dans un Secret Kubernetes non versionné, manifestes validés par kubeconform en mode strict.
- **Infrastructure Scaleway décrite en Terraform** (registre, cluster Kubernetes, PostgreSQL géré, IP de répartiteur, DNS), vérifiée par `terraform plan` ; lancement local complet en une commande avec Docker Compose.

## Architecture

```mermaid
flowchart LR
  U[Navigateur] --> I[Ingress NGINX]
  I -- "/" --> F["frontend<br/>(nginx)"]
  I -- "/api" --> B["backend<br/>(Django, Gunicorn)"]
  B -- "1. enregistre le calcul" --> P[(PostgreSQL)]
  B -- "2. dépose la tâche" --> R[["RabbitMQ<br/>(courtier)"]]
  R -- "3. distribue" --> W[worker Celery]
  W -- "4. écrit le résultat" --> P
  W -. "résultat de la tâche" .-> D[("Redis<br/>(résultats Celery)")]
  S[(Secret Kubernetes)] -. "clé Django, mots de passe" .-> B
```

Parcours d'un calcul :

1. `POST /api/calcul/` avec `{"expression": "(12+30)*2"}` : le backend enregistre le calcul dans PostgreSQL (statut `EN_ATTENTE`), dépose une tâche dans RabbitMQ et renvoie l'identifiant du calcul.
2. Un worker Celery prend la tâche, évalue l'expression, écrit le résultat dans PostgreSQL (statut `TERMINE`) ; Celery garde aussi le résultat de la tâche dans Redis.
3. `GET /api/calcul/<identifiant>/` renvoie `{"statut": "TERMINE", "resultat": 84.0}`.

| Dossier | Contenu |
| --- | --- |
| `application/` | Frontend (HTML, JavaScript, nginx), backend Django REST et tâches Celery, Docker Compose |
| `kubernetes/` | Un dossier par service : Deployment et Service, plus l'Ingress (namespace `darren-marie`) |
| `foundation/` | Terraform pour Scaleway : registre de conteneurs, cluster Kubernetes (Cilium), PostgreSQL géré, IP de répartiteur, enregistrement DNS |

## Lancer en local

Prérequis : Docker avec Docker Compose.

```bash
cd application
cp .env.example .env      # puis remplacer chaque valeur « a-changer »
docker compose up --build
```

- Interface : http://127.0.0.1:8080
- Interface de gestion de RabbitMQ : http://127.0.0.1:15672 (compte défini dans `.env`)

Essai par l'API :

```bash
curl -s -X POST -H 'Content-Type: application/json' -d '{"expression":"(12+30)*2"}' http://127.0.0.1:8080/api/calcul/
curl -s http://127.0.0.1:8080/api/calcul/<identifiant>/
```

## Déployer sur Kubernetes

Les secrets ne sont jamais dans le dépôt : on les crée dans le cluster.

```bash
kubectl create namespace darren-marie
kubectl -n darren-marie create secret generic calculatrice-secrets \
  --from-literal=DJANGO_SECRET_KEY="$(openssl rand -hex 32)" \
  --from-literal=POSTGRES_PASSWORD="<mot de passe>" \
  --from-literal=RABBITMQ_DEFAULT_USER=calculatrice \
  --from-literal=RABBITMQ_DEFAULT_PASS="<mot de passe RabbitMQ>" \
  --from-literal=CELERY_BROKER_URL="amqp://calculatrice:<mot de passe RabbitMQ>@rabbitmq:5672//"
kubectl apply -R -f kubernetes/
```

Les images du frontend et du backend se construisent depuis `application/frontend` et `application/backend`, puis se poussent dans le registre de conteneurs ; le worker Celery utilise l'image du backend.

## Répartition du travail

| Partie | Réalisée par |
| --- | --- |
| Application : backend Django REST, frontend | Darren Touopi |
| Workers Celery et file d'attente RabbitMQ | Darren Touopi |
| Conteneurisation (Dockerfiles, Docker Compose) | Darren Touopi |
| Manifestes Kubernetes (Deployments, Services, Ingress, Secret) | Darren Touopi |
| Infrastructure Scaleway en Terraform (`foundation/`) | Marie Grâce Ntep |

## Limites et suites

- **Valeurs de développement en clair dans les premières versions.** La clé Django, le mot de passe de la base et le compte RabbitMQ par défaut étaient écrits dans le code et les manifestes. Ils sont retirés depuis : tout passe par des variables d'environnement (fichier `.env` non versionné en local, Secret Kubernetes en cluster). Ces valeurs restent visibles dans l'historique Git ; elles ne protègent plus rien, le déploiement sur le cluster de l'école étant arrêté depuis la fin du projet.
- **Terraform au stade du plan.** L'infrastructure Scaleway est décrite et vérifiée par `terraform plan`, pas appliquée. Pour l'appliquer, il manque un groupe de nœuds (`scaleway_k8s_pool`), et l'enregistrement DNS pointe vers une adresse provisoire.
- **Résultat lu dans PostgreSQL.** L'API relit le calcul en base ; le résultat que Celery garde dans Redis n'est pas utilisé. Suite possible : lire le résultat de la tâche dans Redis, ou retirer ce stockage.
- **Évaluation par `eval`**, limitée par une liste blanche de caractères. Un analyseur d'expressions (module `ast`) serait plus sûr.
- **Exploitation** : une seule réplique par service, pas de sondes `readinessProbe` et `livenessProbe`, pas de volume persistant pour PostgreSQL et RabbitMQ, pas de tests automatisés ni de CI (build, tests, gitleaks, kubeconform).
- `application/consumer/Dockerfile` copie un dossier hors de son contexte de construction et ne fonctionne pas : le worker utilise l'image du backend.
