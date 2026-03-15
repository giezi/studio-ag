# Studio Netbird

Server configuration for studio-netbird (91.98.237.0).

## Server Info

- **Hostname:** studio-netbird
- **IP:** 91.98.237.0
- **OS:** Debian 13 (trixie)
- **User:** root

## Installed Software

- Docker Engine 29.3.0 (from official Docker repos)
- Docker Compose v5.1.0
- jq 1.7.1

## SSH Connection

```bash
ssh root@91.98.237.0
```

Optional SSH config entry:

```
Host studio-netbird
    HostName 91.98.237.0
    User root
```

## Config

See `config/` for server configuration files.
