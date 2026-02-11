# Lightweight Samba Docker Setup

This project provides a lightweight Samba file sharing service using Docker Compose. It enables secure file sharing across your network using the SMB protocol.

## Overview

This setup runs a Samba server in a Docker container that:
- Shares files via the SMB/CIFS protocol on port 445
- Creates a shared folder called `TestShare`
- Provides user authentication with configurable credentials
- Mounts local data from the `samba-data` directory

## Prerequisites

- Docker and Docker Compose installed on your system
- For macOS/Linux: [Docker Desktop](https://www.docker.com/products/docker-desktop)
- For Windows: [Docker Desktop](https://www.docker.com/products/docker-desktop) or [Docker on WSL2](https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers)

## Configuration

The Samba service is configured in `lightweight-samba.yml` with the following settings:

**Share Configuration:**
- Share name: `TestShare`
- Share path: `/share`
- Browseable: Yes
- Read-only: No
- Guest access: No
- Access: All users

**User Configuration:**
- Username: `admin`
- Password: `testpass123`

⚠️ **Security Note**: Change the default password (`testpass123`) in the YAML file before using in production environments.

## Directory Structure

```
samba-data/
├── jobs/
│   └── 2026/
│       ├── Enercalc/
│       ├── Excel/
│       ├── FromClient/
│       ├── json/
│       ├── PDFtoClient/
│       ├── PDFtoDWG/
│       ├── PlanCheck/
│       ├── PreviousForms/
│       ├── Profis/
│       └── RISA/
```

The `samba-data` directory is mounted as the Samba share and is accessible via the network.

## Running the Service

### Start the Samba Service

```bash
docker-compose -f lightweight-samba.yml up -d
```

This command:
- Pulls the required Docker image (if not already present)
- Starts the Samba container in detached mode
- Mounts the `samba-data` directory for file sharing

### Stop the Service

```bash
docker-compose -f lightweight-samba.yml down
```

### View Logs

```bash
docker-compose -f lightweight-samba.yml logs -f
```

## Connecting to the Share

### On macOS

1. Open Finder
2. Press `Cmd + K` (or go to Go → Connect to Server)
3. Enter: `smb://admin@localhost/TestShare`
4. When prompted, enter password: `testpass123`

### On Windows

1. Open File Explorer
2. Click the address bar and type: `\\localhost\TestShare` or `\\<your-computer-ip>\TestShare`
3. When prompted, use:
   - Username: `admin`
   - Password: `testpass123`

### On Linux

```bash
smbclient //localhost/TestShare -U admin
```

When prompted, enter password: `testpass123`

## Network Access

To access the Samba share from another computer on your network, replace `localhost` with:
- Your computer's IP address (e.g., `192.168.1.100`)
- Your computer's hostname (e.g., `mycomputer.local`)

## Troubleshooting

**Connection refused:**
- Ensure Docker is running and the container is started: `docker-compose -f lightweight-samba.yml ps`
- Verify port 445 is available: `lsof -i :445` (macOS/Linux)

**Authentication failed:**
- Check credentials in the YAML file
- Verify the USER environment variable format

**Slow performance:**
- Check system resources and Docker's CPU/memory allocation
- Monitor logs: `docker-compose -f lightweight-samba.yml logs`

## Useful Commands

| Command | Description |
|---------|-------------|
| `docker-compose -f lightweight-samba.yml up -d` | Start the service in background |
| `docker-compose -f lightweight-samba.yml down` | Stop the service |
| `docker-compose -f lightweight-samba.yml logs -f` | View real-time logs |
| `docker-compose -f lightweight-samba.yml ps` | Check container status |
| `docker-compose -f lightweight-samba.yml restart` | Restart the service |

## References

- [Samba Docker Image](https://hub.docker.com/r/dperson/samba)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Samba Official Documentation](https://www.samba.org/)


