# MySQL Database & Adminer Service

A production-ready, highly-compatible Docker and Kubernetes setup that hosts a **MySQL 8.0** database service paired with **Adminer** (web-based database management) using the modern, Material-inspired **Hydra Dark Theme**.

## Features

- 🐳 **Docker Compose** configuration with automatic container restart policy (`unless-stopped`).
- ☸️ **Kubernetes** manifests included in the `k8s/` folder for seamless migrations.
- 🎨 **Hydra Dark Theme** pre-configured for a modern and professional database management UI.
- ⚙️ **Fully Parameterized**: Database credentials, host ports, and container timezones are configurable via a `.env` file.
- 🔀 **Cross-Platform Compatibility**: Tested and optimized for macOS Sequoia, Ubuntu Server 24.04, and Windows 11.
- 🔒 **Reverse-Proxy Ready**: Designed to sit behind an instance of Pangolin reverse-proxy with SSO authentication.

---

## Repository Structure

- [.env.example](file:///.env.example): Environment variable template for credentials, ports, and timezone settings.
- [docker-compose.yml](file:///docker-compose.yml): Main configuration for Docker-based local environments.
- [adminer.css](file:///adminer.css): Custom Hydra Dark stylesheet mounted inside the Adminer container.
- [k8s/](file:///k8s/): Directory containing Kubernetes resources:
  - [namespace.yaml](file:///k8s/namespace.yaml): Dedicated namespace setup (`database-services`).
  - [configmap.yaml](file:///k8s/configmap.yaml): Global settings (e.g. `TZ`).
  - [secrets.yaml](file:///k8s/secrets.yaml): Base64 encoded MySQL credentials.
  - [mysql-pv.yaml](file:///k8s/mysql-pv.yaml): Local testing PV and PVC.
  - [mysql-deployment.yaml](file:///k8s/mysql-deployment.yaml): MySQL deployment resource limits and mounts.
  - [mysql-service.yaml](file:///k8s/mysql-service.yaml): Exposes MySQL on port 3306.
  - [adminer-deployment.yaml](file:///k8s/adminer-deployment.yaml): Adminer container mounted with the stylesheet.
  - [adminer-service.yaml](file:///k8s/adminer-service.yaml): Exposes Adminer on port 80.

---

## 🚀 Docker Compose Setup

### 1. Configure Credentials

Duplicate `.env.example` to create a `.env` file:

```bash
cp .env.example .env
```

Edit `.env` to configure your values:

- `TZ`: Container system timezone (Defaults to `America/Argentina/Buenos_Aires`).
- `PORT_ADMINER`: Expose Adminer web interface on host (default: `80`).
- `PORT_MYSQL`: Expose MySQL database interface on host (default: `3306`).
- `MYSQL_DATABASE`: Initial database created on startup.
- `MYSQL_USER` & `MYSQL_PASSWORD`: Non-root MySQL credentials.
- `MYSQL_ROOT_PASSWORD`: Root password of the database server.

### 2. Start the Stack

Run the following command to download images and start the containers in the background:

```bash
docker compose up -d
```

Verify that the containers are running:

```bash
docker compose ps
```

- **Adminer Interface**: Open your browser at `http://localhost` (or the configured `PORT_ADMINER`).
- **MySQL Database**: Accessible on `localhost:3306` (or the configured `PORT_MYSQL`).

### 3. Log In to Adminer

- **System**: Select `MySQL`.
- **Server**: Type `mysql` (the service name in docker-compose.yml).
- **Username**: Enter your `MYSQL_USER` or `root`.
- **Password**: Enter the corresponding password configured in `.env`.
- **Database**: Enter the `MYSQL_DATABASE` name.

---

## ☸️ Kubernetes Setup (Future-Proof Deployment)

To deploy this project to a Kubernetes cluster (e.g. Minikube, MicroK8s, Docker Desktop Kubernetes, or Ubuntu/Mac server workloads):

### 1. Apply Namespace

```bash
kubectl apply -f k8s/namespace.yaml
```

### 2. Create the Custom Theme ConfigMap

To avoid copying the 133KB stylesheet into YAML files, Kubernetes mounts it from a ConfigMap created dynamically from your local `adminer.css`:

```bash
kubectl create configmap adminer-theme --from-file=adminer.css -n database-services
```

### 3. Deploy Environment Settings & Secrets

Update base64 values in [k8s/secrets.yaml](file:///k8s/secrets.yaml) using the output of `echo -n "value" | base64` if customizing. Then run:

```bash
kubectl apply -f k8s/configmap.yaml -f k8s/secrets.yaml
```

### 4. Setup Storage

Deploy the local storage components (PV/PVC):

```bash
kubectl apply -f k8s/mysql-pv.yaml
```

### 5. Deploy Services & Deployments

```bash
kubectl apply -f k8s/mysql-deployment.yaml -f k8s/mysql-service.yaml
kubectl apply -f k8s/adminer-deployment.yaml -f k8s/adminer-service.yaml
```

### Pangolin / Ingress Integration Note

Both services use type `LoadBalancer` by default to mimic port exposure natively on local systems. When deploying behind a reverse-proxy (e.g. Pangolin SSO) in production:

1. Change `type: LoadBalancer` to `type: ClusterIP` inside `adminer-service.yaml` and `mysql-service.yaml`.
2. Configure your Ingress resource (or Pangolin proxy) to route external domain traffic (like `db.yourhome.server`) to `adminer-service` on port `80`.

---

## 💻 OS-Specific Considerations

### macOS Sequoia (Home Server)

- macOS occasionally runs local system processes (like AirPlay Receiver) on port `5000` or web services on port `80`. Ensure port `80` is free, or customize `PORT_ADMINER` in `.env` to another port (e.g. `8080`) before mapping to reverse proxies.
- Named volumes (`atlas_institute_data`) are used to ensure optimal file-system read/write speeds, circumventing macOS virtualization bind-mount performance penalties.

### Ubuntu Server 24.04

- Ensure that a native MySQL instance (`sudo systemctl status mysql`) is not running and blocking port `3306` on the host.
- If port `80` is blocked by Nginx or Apache, configure your `.env` to route Adminer to an alternate port and let Pangolin reverse-proxy route traffic accordingly.

### Windows 11

- Running Docker Desktop utilizing the WSL2 back-end is highly recommended.
- File paths in `.env` and `docker-compose.yml` are fully dynamic and native-friendly, removing directory resolving path issues on Windows.
