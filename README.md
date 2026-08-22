# RouterOS (Docker)

Run MikroTik RouterOS CHR inside Docker via QEMU using the community image [`evilfreelancer/docker-routeros`](https://github.com/EvilFreelancer/docker-routeros). Intended for lab and development use.

## Prerequisites

- Docker Engine with Compose v2
- `/dev/net/tun` on the host
- `/dev/kvm` optional (much faster). Default Compose does **not** require it.

## Quick start

```bash
cp .env.example .env
docker compose up -d
```

Wait 30–60 seconds for RouterOS to finish booting (longer without KVM), then connect.

### Faster boot with KVM

If `/dev/kvm` exists on the host:

```bash
docker compose -f docker-compose.yml -f docker-compose.kvm.yml up -d
```

## Ports (defaults)

| Host port | Guest / service |
|-----------|-----------------|
| `2222`    | SSH             |
| `2223`    | Telnet          |
| `8080`    | WebFig (HTTP)   |
| `8291`    | Winbox          |
| `8728`    | API             |
| `8729`    | API (SSL)       |
| `5900`    | VNC             |

Change host ports in `.env` (see `.env.example`).

## First login

Default credentials on a fresh CHR:

- Username: `admin`
- Password: *(empty)*

SSH example:

```bash
ssh -p 2222 admin@127.0.0.1
```

Set a password after first login. WebFig: `http://127.0.0.1:8080`.

## Persistence

CHR disk state is stored under `./routeros_data` (or whatever `DATA_DIR` you set). That directory is gitignored.

## Useful commands

```bash
docker compose up -d          # start
docker compose logs -f        # follow logs
docker compose down           # stop (keeps data volume/dir)
docker compose pull           # update image
```

## Networks

Compose attaches the container to two networks:

- **default** — used for host port publishing into the QEMU guest
- **routeros_net** — bridge so other containers can talk to RouterOS on the shared network

## Upstream

Image and more examples: [EvilFreelancer/docker-routeros](https://github.com/EvilFreelancer/docker-routeros)
