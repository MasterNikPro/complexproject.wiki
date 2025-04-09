# Log‑Collector — Technical Overview & Quick‑Start

**Log‑Collector** is a lightweight Docker‑based agent that gathers connection logs from three local Vagrant SFTP VMs and forwards them to a remote Flask server via HTTP.

The agent exposes a single REST endpoint&nbsp;`POST /trigger_upload` which:

1. Connects to each VM (`sftp1 … sftp3`) over SSH (key‑based).  
2. Copies `/home/sftpuser/connection_log.txt` into its own `./logs/` directory.  
3. Uploads each file to `http://<REMOTE_IP>:5000/upload_log` using a Bearer API key.  
4. Returns a JSON report listing `uploaded` and `failed` hosts.

The remote server (already deployed) handles storage and visualisation; the client only needs the server’s IP address and the API key.

---

## Repository Layout

| Path / File        | Purpose                                                         |
|--------------------|-----------------------------------------------------------------|
| `Vagrantfile`      | Defines three Ubuntu VMs with fixed IPs `192.168.56.11‑13`.     |
| `log.py`           | Flask app that collects logs & uploads them.                    |
| `Dockerfile`       | Multi‑stage build (Python 3.12‑slim → distroless).              |
| `run_all.sh`       | Helper script: keygen → Vagrant up → build → slim → run.        |
| `requirements.txt` | Flask, Paramiko, Requests.                                      |
| `.dockerignore`    | Excludes cache files and other build noise.                     |

---

## Local Quick‑Start

> **Prerequisites:** Git, VirtualBox 7+, Vagrant 2.3+, Docker 24+, docker‑slim, and the remote server IP (e.g. `100.73.158.1`).  
> Run all commands from the project’s **`task3/`** directory.

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your‑org>/log-collector.git
   cd log-collector/task3
2. **Generate an SSH keypair (one‑time)**
    ```bash
    ssh-keygen -t rsa -b 2048 -f id_rsa -N ""
    chmod 600 id_rsa
    chmod 644 id_rsa.pub
3. **Start the Vagrant VMs**
   ```bash
   vagrant up          # launches sftp1, sftp2, sftp3
   vagrant status      # ensure all are running
4. **Build the Docker image**
   ```bash
   docker build -t log-client .
5. **Minify the image with docker‑slim**
   ```bash
   docker-slim build --http-probe=false --tag log-client-slim log-client
6. **Run the client container**
   ```bash
   docker run --rm --network host \
   -v "$PWD/id_rsa:/tmp/id_rsa:ro" \
   -e SSH_KEY_PATH=/tmp/id_rsa \
   -e AWS_SERVER_IP=100.73.158.1 \
   -e API_KEY=my_secret_key \
   log-client-slim

   