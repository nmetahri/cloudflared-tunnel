# cloudflared-tunnel

Reusable Cloudflare Tunnel compose fragment for self-hosted projects.

## Why

Multiple projects (e.g. UpcycleVision-Backend, MyImmich) expose services through Cloudflare Tunnels. The container definition is identical across them — only the per-project `config.yaml` (hostname → service routes) and tunnel credentials differ. This repo holds the shared piece; each consumer keeps its own routes + secrets locally.

## Layout

```
tunnel.compose.yml      # Compose fragment, included by consumer projects
config.example.yaml     # Template for the per-project config.yaml
.gitignore              # Blocks accidental secret commits
```

## Consumer setup

1. **Add as submodule**

   ```bash
   git submodule add <remote-url> cloudflared-tunnel
   ```

2. **Create the project's local cloudflared dir** (NOT in this submodule)

   ```bash
   mkdir cloudflared
   cp cloudflared-tunnel/config.example.yaml cloudflared/config.yaml
   # Edit cloudflared/config.yaml: set hostnames + service targets
   # Place <TUNNEL_UUID>.json credentials file inside cloudflared/
   ```

   Add to project `.gitignore`:

   ```
   cloudflared/*.json
   cloudflared/config.yaml
   ```

3. **Set env vars** in project `.env`:

   ```env
   TUNNEL_UUID=<your-tunnel-uuid>
   CLOUDFLARED_CONFIG_PATH=./cloudflared
   ```

4. **Include the fragment** in project `docker-compose.yml`:

   ```yaml
   include:
     - path: cloudflared-tunnel/tunnel.compose.yml
       # Required: resolve the fragment's relative paths against the project,
       # not the submodule dir. Otherwise ${CLOUDFLARED_CONFIG_PATH:-./cloudflared}
       # resolves to <project>/cloudflared-tunnel/cloudflared and the bind mount breaks.
       project_directory: .

   services:
     cloudflared-tunnel:
       networks:
         - my-project-network
       depends_on:
         - my-app

     my-app:
       # ...
       networks:
         - my-project-network

   networks:
     my-project-network:
       driver: bridge
   ```

5. **Start**

   ```bash
   docker compose up -d
   ```

## Creating the tunnel (one-time, per project)

```bash
cloudflared tunnel login
cloudflared tunnel create <tunnel-name>
# Outputs UUID + writes ~/.cloudflared/<UUID>.json
# Move JSON into project cloudflared/ dir
cloudflared tunnel route dns <tunnel-name> app.example.com
```

## Requirements

- Docker Compose v2.20+ (for the `include:` directive).
- `cloudflared` CLI for tunnel creation only (not needed at runtime — the container runs the tunnel).
