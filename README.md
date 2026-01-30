# Raspberry Pi Homelab

This project is a private homelab running on **Raspberry Pi 5 (8GB RAM)** in a home network.  
The goal is to provide a set of useful self-hosted services available only inside a private VPN.

Access to all services is possible exclusively through a VPN tunnel running on the host
(PiVPN + WireGuard). Docker containers are not exposed directly to the public Internet.

VPN configuration (keys, ports, certificates) is intentionally not part of this repository
for security reasons.

---

## Network and Access

The VPN runs on the host system (outside Docker).

For access from outside the local network the router may require:
- Port forwarding (NAT) for the WireGuard port
- Static local IP for the Raspberry Pi
- Public IP or DDNS

After connecting to the VPN, all services are reachable via the VPN interface IP.

---

## Running the stack

```bash
cp .env.example .env
nano .env
docker compose up -d
```

The `.env` file contains secrets and host-specific paths and is not committed to the repository.

---

## Services

### Portainer – Docker management  
Website: https://www.portainer.io  
Ports:
- 9000 (HTTP)
- 9443 (HTTPS)

Web UI for managing containers, volumes and viewing logs.

---

### Jellyfin – Media server  
Website: https://jellyfin.org  
Port:
- 8096

Private media server for movies and music, accessible via web UI and client applications.  
Media storage is mounted from the host via a configurable volume defined in `.env`.

---

### Pi-hole – Network-wide DNS ad blocker  
Website: https://pi-hole.net  
Ports:
- 53 (TCP/UDP – DNS)
- 80 (Web UI)
- 443 (Web UI HTTPS)

Pi-hole acts as the DNS server for VPN clients and blocks ads and trackers.

To make Pi-hole effective, clients must use it as their DNS server.  
Modern browsers may bypass it using **DNS over HTTPS (DoH)**, which should be or overwritten by OS dns.

Ad-blocking test page:  
https://fuzzthepiguy.tech/adtest/

---

### Nextcloud – Private cloud  
Website: https://nextcloud.com  
Port:
- 8080

Self-hosted cloud platform for file storage and collaboration.  
It runs together with a MariaDB database on a dedicated Docker network.

---

## Summary

- Hardware: Raspberry Pi 5 (8GB RAM)
- VPN: PiVPN + WireGuard (host level)
- Containers:
  - Portainer
  - Jellyfin
  - Pi-hole
  - Nextcloud + MariaDB
- Access: VPN only
- All services defined in a single `docker-compose.yml`
- Secrets and local paths stored in `.env`