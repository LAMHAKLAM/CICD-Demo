# CI/CD Reference: Dev Machine (Mac)→ GitHub Actions → GHCR → Target Server (VPS)

A quick, zero-fluff reference so you can understand the entire flow in 30 seconds—even years later.



![cicd-diagram](images/cicd-diagram.png)

![cicd-diagram](images/github-infra.jpg)

---

## 1. Visual Flow Diagram

```text
+--------------------+      git push origin main      +----------------------------------+
|   LOCAL (Mac)      | -----------------------------> |       GITHUB (Cloud)             |
|                    |   (Auth: SSH key or PAT with   |                                  |
| - index.html / app |    `repo` + `workflow` scope)  | 1. Actions Runner starts (VM)    |
| - Dockerfile       |                                | 2. [CI] Test / Lint (optional)   |
| - .github/workflows|                                | 3. Build Docker image            |
|   /deploy.yml      |                                | 4. Push image (lowercase!)       |
+--------------------+                                |    -> ghcr.io/<user>/<repo>      |
                                                      | 5. SSH into VPS using Secrets:   |
                                                      |    VPS_HOST, VPS_USER,           |
                                                      |    VPS_SSH_KEY (private key)     |
                                                      +----------------+-----------------+
                                                                       |
                                                                       | SSH (appleboy/ssh-action)
                                                                       v
                                                      +----------------------------------+
                                                      |       VPS (Linux Server)         |
                                                      |                                  |
                                                      | ~/.ssh/authorized_keys           |
                                                      |   (contains matching .pub lock)  |
                                                      |                                  |
                                                      | /opt/<app>/docker-compose.yml    |
                                                      |   - image: ghcr.io/user/app      |
                                                      |   - ports: "8080:80"             |
                                                      |   - .env (stays on VPS only!)    |
                                                      |                                  |
                                                      | [CD] docker compose pull         |
                                                      | [CD] docker compose up -d        |
                                                      | [Check] curl -fsS localhost:8080 |
                                                      | [Clean] docker image prune -f    |
                                                      +----------------------------------+
```

---

## 2. Where Every Piece Lives (and What It Does)

| Location | File / Setting | Exact Purpose |
| :--- | :--- | :--- |
| **Mac** | `Dockerfile` | Blueprint for the container image (`FROM nginx:alpine` = base OS + web server). Runs on GitHub's runner, **not** directly on your VPS. |
| **Mac** | `.github/workflows/deploy.yml` | Pipeline instructions: when to run, how to build/push, and what SSH commands to execute on the VPS. |
| **GitHub** | `Settings → Secrets` | Encrypted values (`VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`) injected at runtime so keys never touch Git. |
| **GitHub** | `ghcr.io` (Packages) | Stores the built Docker image. **New packages default to Private**, even on public repos. |
| **VPS** | `~/.ssh/authorized_keys` | Holds the `.pub` key (the **lock**). GitHub holds the private key (the **key**). |
| **VPS** | `/opt/<app>/docker-compose.yml` | Defines the running container, port mapping (`HOST:CONTAINER`, e.g., `8080:80`), restart policy, and volumes. |
| **VPS** | `/opt/<app>/.env` | Runtime secrets/configs (never committed to Git). |

---

## 3. Core Definitions (No Confusion)

* **GitHub** = Code hosting & collaboration platform (the warehouse).
* **GitHub Actions** = Automation engine inside GitHub (the conveyor belt).
* **CI (Continuous Integration)** = Automatically testing and building code on every push/PR before it reaches production.
* **CD (Continuous Deployment)** = Automatically pulling and restarting the new container on your VPS (`docker compose pull && docker compose up -d`).
* **Smoke Test / Health Check** = A quick check right after deploy (e.g., `curl -fsS http://localhost:8080`) so Actions fails red if the app doesn't respond.
* **Monitoring** = *Ongoing* health/uptime checks after deployment (Prometheus, Grafana, alerts)—separate from CI/CD.
* **Docker `name:tag`** = `nginx:alpine` means **Nginx** (web server) running on **Alpine Linux** (tiny OS). Pin versions (e.g., `nginx:1.27-alpine`) for production.

---

## 4. The 3 Separate Auth Rules (Most Common Confusion)

1. **Mac → GitHub (`git push`)**
   * Password auth is disabled.
   * Use **SSH key** (`git@github.com:...`) OR a **Personal Access Token (PAT classic)** with `repo` + `workflow` scopes.
2. **GitHub Runner → VPS (SSH deploy)**
   * Generate a dedicated key pair (`ed25519`).
   * **Public key (`.pub`)** → VPS `~/.ssh/authorized_keys`.
   * **Private key** → GitHub Secret `VPS_SSH_KEY` (delete the private key from the VPS afterward if you generated it there).
3. **VPS <--GHCR (`docker compose pull`)**
   
   * Only needed if the GHCR package is **Private**.
   * Run once on the VPS:
     ```bash
     echo "ghp_YOUR_READ_PACKAGES_TOKEN" | docker login ghcr.io -u YOUR_USERNAME --password-stdin
     ```
   * *(Alternative: set package visibility to **Public** under GitHub → Packages → Package settings.)*

---

## 5. The 4 Gotchas That Will Bite You Again

1. **Image names MUST be lowercase:** `ghcr.io/LAMHAKLAM/CICD-Demo:latest` fails. Always use `ghcr.io/lamhaklam/cicd-demo:latest` in `docker-compose.yml` and lowercase it in `deploy.yml`.
2. **Actions stops after `up -d`:** Unless you add `curl -fsS http://localhost:8080` or `docker compose up -d --wait`, Actions marks the deploy green even if the app crashes 1 second later.
3. **Never edit `nginx.conf` / `default.conf` inside the container:** Changes get wiped on the next deploy. Keep it in Git and `COPY` it in `Dockerfile` (or mount it read-only via `volumes:` in `docker-compose.yml`).
4. **Port mapping is `HOST:CONTAINER`:** `"8080:80"` forwards VPS port `8080` to container port `80`. Only use `"80:80"` if nothing else on the VPS is already bound to port `80` (`ss -tlnp | grep :80`).
5. **The VPS :** Files like `README.md` or `deploy.yml` stay on GitHub. Only files `COPY`'d by `Dockerfile` end up inside the running container; `/opt/<app>/` on the VPS only holds customized `docker-compose.yml` and `.env`.

---

## 6. Minimal Working `deploy.yml`

```yaml
name: Build and Deploy

on:
  push:
    branches: [ "main" ]
    paths-ignore:
      - '*.md'
      - 'images/**'
      - '.gitignore'

permissions:
  contents: read
  packages: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Log in to GHCR
        run: echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin

      - name: Build and push (SHA + latest)
        run: |
          SHORT_SHA="${GITHUB_SHA::7}"
          IMAGE="ghcr.io/$(echo '${{ github.repository }}' | tr '[:upper:]' '[:lower:]')"
          docker build \
            --label org.opencontainers.image.revision="$SHORT_SHA" \
            -t "$IMAGE:$SHORT_SHA" -t "$IMAGE:latest" .
          docker push "$IMAGE:$SHORT_SHA"
          docker push "$IMAGE:latest"

      - name: Deploy to VPS
        uses: appleboy/ssh-action@v1.2.5
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            cd /opt/cicd-demo
            docker compose pull
            docker compose up -d --wait
            sleep 3
            curl -fsS http://localhost:8080
            docker image prune -f
```

**Check running version / quick rollback (on VPS):**

Bash

```shell
# Read Git SHA directly from container label
docker inspect -f '{{index .Config.Labels "org.opencontainers.image.revision"}}' cicd-demo-web-1

# Roll back web only to a previous SHA tag (replace <OLD_SHA>)
sed -i 's|cicd-demo:latest|cicd-demo:<OLD_SHA>|' docker-compose.yml
docker compose pull web && docker compose up -d --wait web
```



### 7. VPS Personal Access Token  PAT strictly at `read:packages` only.**

(two different jobs):

| **Where it's used**                | **Job**                                               | **Required scopes (classic PAT)** |
| ---------------------------------- | ----------------------------------------------------- | --------------------------------- |
| **[VPS]** (`docker login ghcr.io`) | Pull your private Docker image                        | **`read:packages` only**          |
| **[MAC]** (`git push`)             | Push code + `.github/workflows/deploy.yml` over HTTPS | `repo` + `workflow`               |

**Why not give the VPS token `repo` or `workflow`?** Principle of least privilege: the VPS only downloads compiled images, so it should never have permission to read your source code or modify your GitHub repo/workflows if the server is compromised.



-LAM HAK LAM