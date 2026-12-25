# Docker Container Vulnerability Assessment (Trivy)

A container security assessment conducted during my internship at **NewtonAI Technologies / BIA®**. The goal was to deploy a deliberately vulnerable web application (**DVWA**) using Docker, scan the image for known CVEs and secrets using **Trivy**, and document practical remediation steps.

## Environment & Tools
- **OS:** Kali Linux (VMware)
- **Containerization:** Docker (`27.5.1`)
- **Target:** `vulnerables/web-dvwa` (Debian 9.5 base image, accessed at `http://localhost:8080`)
- **Scanner:** Trivy

## Key Commands Used
```bash
# Start Docker and deploy DVWA
sudo systemctl start docker
docker run -d -p 8080:80 vulnerables/web-dvwa

# Scan container image with Trivy
trivy image vulnerables/web-dvwa
