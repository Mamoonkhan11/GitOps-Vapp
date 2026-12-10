## GitOps-Vapp

Java Spring MVC web application (`gitops_org:vprofile`, WAR packaging) with an automated GitHub Actions CI/CD and GitOps pipeline targeting Amazon ECR and a separate Helm configuration repository (`GitOps-Vhelm`).

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language & Runtime | Java 21 (Temurin), Tomcat 10 (`tomcat:10-jdk21`) |
| Framework | Spring MVC 6.0.11, Spring Security 6.1.2, Spring Data JPA 3.1.2, Hibernate |
| Build & Quality | Apache Maven, JUnit / Mockito, Checkstyle, SonarQube (self-hosted on EC2) |
| Containers | Docker (multi-stage app build, Nginx web proxy, MySQL 8.0.33) |
| CI/CD & GitOps | GitHub Actions, Amazon ECR, `yq`, Helm repository (`GitOps-Vhelm`) |

---

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml                        # GitHub Actions CI/CD & GitOps pipeline
├── .gitignore                            # Git ignore rules for Maven, Java, IDEs, and SonarQube
├── Docker-files/
│   ├── app/
│   │   ├── Dockerfile                    # Single-stage Tomcat runtime image (expects prebuilt WAR)
│   │   └── multistage/
│   │       └── Dockerfile                # Multi-stage Maven build + Tomcat 10 runtime image
│   ├── db/
│   │   ├── Dockerfile                    # MySQL 8.0.33 image initialized with db_backup.sql
│   │   └── db_backup.sql
│   └── web/
│       ├── Dockerfile                    # Nginx reverse proxy image
│       └── nginvproapp.conf
├── src/
│   ├── main/
│   │   ├── java/                         # Controllers, models, repositories, services, utils, validators
│   │   ├── resources/                    # application.properties, logback.xml, SQL scripts
│   │   └── webapp/                       # Spring XML configs and JSP views
│   └── test/java/                        # Unit tests (MockMvc & model tests)
├── pom.xml                               # Maven project descriptor (produces target/vprofile-v2.war)
└── sonar-project.properties              # SonarQube project & report configuration
```

---

## CI/CD Pipeline Flow

Defined in [ci.yml](.github/workflows/ci.yml):

| Trigger | Pipeline Behavior |
| --- | --- |
| Push to a feature branch | No workflow runs |
| Pull Request to `main` | Runs `build-and-sonar` only |
| Push / Merge to `main` | Runs `docker-build-push`, then `update-helm` |

### 1. `build-and-sonar` (PRs to `main`)

- Checks out full git history (`fetch-depth: 0`) and sets up Temurin JDK 21.
- Restores Maven (`~/.m2/repository`) and SonarQube (`~/.sonar/cache`) caches.
- Runs `mvn -B clean package checkstyle:checkstyle` to build `target/vprofile-v2.war`, execute unit tests (`target/surefire-reports/`), and generate `target/checkstyle-result.xml`.
- Runs `sonarsource/sonarqube-scan-action@v2` using [sonar-project.properties](sonar-project.properties).
- Runs `sonarsource/sonarqube-quality-gate-action@v1.1.0` and fails the check if the Quality Gate fails.

### 2. `docker-build-push` (Push to `main`)

- Authenticates to AWS and Amazon ECR.
- Builds the image with [Docker-files/app/multistage/Dockerfile](Docker-files/app/multistage/Dockerfile).
- Tags and pushes both `:<commit-sha>` (`${{ github.sha }}`) and `:latest` to `${{ vars.ECR_REPOSITORY }}`.
- Exposes `image_tag` and `ecr_registry` as job outputs.

### 3. `update-helm` (Push to `main`, after `docker-build-push`)

- Checks out `${{ secrets.HELM_REPO_USER }}/${{ vars.HELM_REPO_NAME }}` into `GitOps-Vhelm/` using `GITOPS_PAT`.
- Updates `.app.image` and `.app.tag` in `gitops-Vhelm/values.yaml` with `yq`.
- Opens a Pull Request against `main` in the Helm repository on branch `deploy/image-<commit-sha>` using `peter-evans/create-pull-request@v7` (avoiding direct pushes to protected `main`).
- Sends a status notification to Slack if `SLACK_WEBHOOK` is configured.

---

## GitHub Environment Setup (`production`)

All jobs run under the GitHub `production` environment.

### Secrets

| Secret | Description |
| --- | --- |
| `SONAR_TOKEN` | Authentication token for self-hosted SonarQube |
| `AWS_ACCESS_KEY_ID` | IAM access key with ECR push permissions |
| `AWS_SECRET_ACCESS_KEY` | IAM secret key for AWS authentication |
| `HELM_REPO_USER` | GitHub owner/username of the Helm repository |
| `GITOPS_PAT` | Personal Access Token with push access to the Helm repo |
| `SLACK_WEBHOOK` | Incoming webhook URL for deployment notifications |

### Variables

| Variable | Example / Value | Description |
| --- | --- | --- |
| `AWS_REGION` | `us-east-1` | AWS region hosting the ECR repository |
| `ECR_REPOSITORY` | `gitops/vimage` | Amazon ECR repository name |
| `HELM_REPO_NAME` | `GitOps-Vhelm` | Helm repository name |
| `SONAR_HOST_URL` | `http://<ec2-host>:9000` | URL of the self-hosted SonarQube server |

### Branch Protection

- Require the **`Build, Test, Checkstyle & SonarQube`** status check on `main` to block PR merges when the build, tests, or SonarQube Quality Gate fail.
- Ensure the `production` environment allows PR branches (no deployment branch restriction blocking `pull_request` runs) so `build-and-sonar` can access `SONAR_TOKEN` and `SONAR_HOST_URL`.

---

## Local Development

### Build & Test with Maven

```bash
# Compile, run unit tests, and package target/vprofile-v2.war
mvn -B clean package

# Generate Checkstyle report (target/checkstyle-result.xml)
mvn -B checkstyle:checkstyle
```

### Build Docker Images Locally

```bash
# Application (multi-stage)
docker build -f Docker-files/app/multistage/Dockerfile -t vprofile-app:local .

# Database (MySQL 8.0.33)
docker build -f Docker-files/db/Dockerfile -t vprofile-db:local Docker-files/db

# Web proxy (Nginx)
docker build -f Docker-files/web/Dockerfile -t vprofile-web:local Docker-files/web
```
