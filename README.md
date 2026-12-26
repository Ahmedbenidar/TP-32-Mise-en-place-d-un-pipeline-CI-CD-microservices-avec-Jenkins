# TP 32 — CI/CD Jenkins, GitHub, SonarQube, Docker Compose et Ngrok

Mise en place d'une chaîne CI/CD complète pour deux microservices Spring Boot : le code est poussé sur GitHub, Jenkins récupère le dépôt, construit les services, les analyse avec SonarQube et les déploie via Docker Compose derrière une gateway Nginx. Ngrok expose Jenkins pour recevoir les webhooks GitHub.

## Aperçu

### Pipeline Jenkins (#26 — SUCCESS)

<img width="677" height="319" alt="Screenshot 2026-12-26 215451" src="https://github.com/user-attachments/assets/8d94b5cf-6ac7-4585-af25-ecbf86bde4a9" />

### Gateway : API en direct

![Gateway](screenshots/02-gateway-api.png)

### Docker Compose

![Docker Compose](screenshots/03-docker-compose-ps.png)

### Analyse SonarQube — Quality Gate `Passed`, note A sur toutes les catégories

#### Service Car

![SonarQube Car](screenshots/02-sonarqube-car.png)

#### Service Client

![SonarQube Client](screenshots/03-sonarqube-client.png)

## Architecture

```mermaid
flowchart LR
    Dev[Developeur] -- git push --> GH[(GitHub)]
    GH -- webhook --> NG[Ngrok] --> J[Jenkins :8090]
    J -- Jenkinsfile --> Build[Build Maven car / client]
    Build --> SQ[SonarQube :9999]
    J --> DC[docker compose up]
    DC --> GW[Gateway Nginx :8081]
    GW --> Car[car :8082]
    GW --> Cli[client :8083]
    Car --> DB[(MySQL :3306)]
    Cli --> DB
    DC --> EU[Eureka UI :8762]
