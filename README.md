# OpenCode Web Interface - Synology NAS Deployment

Docker container for hosting opencode's web interface on Synology NAS (DSM 7.2+ with Container Manager).

## Prerequisites

- Synology NAS running DSM 7.2 or later
- Container Manager package installed
- SSH access to your NAS (optional, for easier setup)

## Quick Start

### 1. Prepare Directory

Create a folder on your NAS (e.g., `/volume1/docker/opencode`) and upload these files:
- `Dockerfile`
- `docker-compose.yml`
- `.env` (copy from `.env.example` and set your password)

### 2. Create Required Directories

Create these folders on your NAS:
```
/volume1/docker/opencode/config
/volume1/docker/opencode/data
/volume1/docker/opencode/projects
```

### 3. (Optional) Add SSH Keys

If you need git access, copy your SSH keys:
```bash
# On your NAS via SSH
mkdir -p ~/.ssh
chmod 700 ~/.ssh
# Copy your public/private keys to ~/.ssh/
```

### 4. Deploy via SSH

SSH into your NAS and run:
```bash
cd /volume1/docker/opencode
docker compose up -d
```

Or via Container Manager UI:
1. Open Container Manager
2. Select "Project" → "Create"
3. Choose the folder containing your files
4. Click "Edit" and set `OPENCODE_PASSWORD` in environment variables
5. Deploy

## Access

Open your browser and navigate to:
```
http://<your-nas-ip>:4096
```

Login with:
- Username: `opencode`
- Password: (whatever you set in `.env`)

## Volume Mounts

| Host Path | Container Path | Purpose |
|-----------|----------------|---------|
| `./config` | `/home/opencode/.config/opencode` | Configuration, agents, plugins |
| `./data` | `/home/opencode/.local/share/opencode` | Auth tokens, sessions, logs |
| `./projects` | `/projects` | Your code projects |
| `~/.ssh` | `/home/opencode/.ssh:ro` | SSH keys for git operations |

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENCODE_PASSWORD` | (required) | HTTP Basic Auth password |
| `OPENCODE_HOSTNAME` | `0.0.0.0` | Bind address |

### Custom Configuration

Edit the config file at `./config/opencode.json`:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "server": {
    "port": 4096,
    "hostname": "0.0.0.0"
  }
}
```

## Troubleshooting

### Container won't start
Check logs: `docker logs opencode`

### Can't login
Ensure `OPENCODE_PASSWORD` is set in your `.env` file and container was recreated after changes.

### Git operations fail
Verify SSH keys are in `~/.ssh` and have correct permissions:
```bash
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
```

### Port already in use
Change port mapping in `docker-compose.yml`:
```yaml
ports:
  - "8096:4096"  # Now access at :8096
```

## Updating

```bash
cd /volume1/docker/opencode
docker compose down
docker compose build --no-cache
docker compose up -d
```

## Notes

- Default port: `4096`
- Authentication: HTTP Basic Auth (username: `opencode`)
- Data persists across restarts via volume mounts
- Health check monitors `/doc` endpoint
