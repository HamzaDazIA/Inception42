*This project has been created as part of the 42 curriculum by hdazia.*

# Inception

**A Docker Compose infrastructure project with WordPress, NGINX, MariaDB, and five supporting services.**

Each service is built from a Debian Bookworm base using a custom Dockerfile. The project explores container images, service networking, TLS, persistent storage, and automated service initialization.

[Quick start](#quick-start) · [Architecture](#architecture) · [Services](#services) · [Operations](#operations) · [Developer guide](DEV_DOC.md) · [User guide](USER_DOC.md)

## Architecture

```mermaid
flowchart LR
    Browser[Browser] -->|HTTPS :443| NGINX
    NGINX -->|FastCGI :9000| WordPress[WordPress / PHP-FPM]
    WordPress -->|:3306| MariaDB
    WordPress -->|:6379| Redis
    NGINX --- Files[(WordPress files)]
    WordPress --- Files
    FTP --- Files
    MariaDB --- Database[(Database files)]
```

All services share the `docker-networks` bridge network. NGINX is the WordPress HTTPS entry point; the bonus services also publish their own ports.

## Services

| Service | Purpose | Host access |
| --- | --- | --- |
| NGINX | TLS 1.2/1.3 and PHP request forwarding | `https://hdazia.42.fr` |
| WordPress / PHP-FPM 8.2 | CMS, initialized through WP-CLI | Through NGINX |
| MariaDB | WordPress database | Internal port 3306 |
| Redis | WordPress object cache | Internal port 6379 |
| Adminer | Database administration interface | `http://hdazia.42.fr:8080` |
| vsftpd | Access to WordPress files | Port 21; passive ports 21000–21010 |
| Static site / Lighttpd | Standalone HTML page | `http://hdazia.42.fr:9090` |
| cAdvisor | Container resource monitoring | `http://hdazia.42.fr:9080` |

## Quick start

### 1. Prepare the host

Use a Linux host or VM with Docker Engine, Docker Compose v2, Make, and permission to run Docker. The Compose file uses Linux host paths.

```bash
git clone https://github.com/HamzaDazIA/Inception42.git
cd Inception42
sudo mkdir -p /home/hdazia/data/wordpress /home/hdazia/data/mariadb
mkdir -p secrets
```

Add this entry to `/etc/hosts` on the machine where you will open the site:

```text
127.0.0.1 hdazia.42.fr
```

If Docker runs in a separate VM, use the VM's reachable IP instead of `127.0.0.1`.

### 2. Configure the services

Create `srcs/.env`:

```dotenv
DOMAIN_NAME=hdazia.42.fr
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
WORDPRESS_TITLE=Inception
WORDPRESS_ADMIN_USER=siteowner
WORDPRESS_ADMIN_EMAIL=siteowner@example.com
WORDPRESS_USER=author
WORDPRESS_EMAIL=author@example.com
FTP_USER=ftpuser
```

The NGINX configuration also sets `server_name hdazia.42.fr`. Update [nginx.conf](srcs/requirements/nginx/conf/nginx.conf) and your hosts entry if you choose another domain.

### 3. Create local password files

Create each file below with its own password as plain text:

| File | Purpose |
| --- | --- |
| `secrets/db_password.txt` | Database user password |
| `secrets/db_root_password.txt` | Database root password |
| `secrets/wordpress_admin_password.txt` | WordPress administrator password |
| `secrets/wordpress_password.txt` | WordPress author password |
| `secrets/ftp_password.txt` | FTP password |

Compose mounts these files at `/run/secrets/<secret-name>`. In this local Compose setup, the source files remain ordinary files on the host; this does not provide encrypted Swarm secret storage. Keep `secrets/` and `srcs/.env` out of commits.

### 4. Check the Redis build filename

The repository currently tracks the Redis build file as lowercase `dockerfile`, while Compose uses the default Dockerfile name. On a case-sensitive Linux filesystem, create the expected filename before building:

```bash
cp srcs/requirements/bonus/redis/dockerfile srcs/requirements/bonus/redis/Dockerfile
```

Alternatively, configure that service's build definition to use `dockerfile: dockerfile`.

### 5. Build and start

```bash
docker compose -f srcs/docker-compose.yml config --quiet
make up
docker compose -f srcs/docker-compose.yml ps
```

Open `https://hdazia.42.fr`. NGINX generates a self-signed certificate, so a browser certificate warning is expected for this local environment.

WordPress initialization downloads WordPress and plugins. The first startup needs network access and may take longer than later runs.

## Operations

| Command | Behavior |
| --- | --- |
| `make up` | Build images and start services in the background |
| `make down` | Stop and remove stack containers and networks |
| `make clean` | Run Compose down with volume removal and orphan cleanup |
| `make fclean` | Run `clean`, then `docker image prune -af` |
| `make re` | Run `fclean`, then build and start |

`make fclean` and `make re` prune **all unused Docker images on the host**, including images unrelated to this project. Use `make down` for a routine stop.

Useful inspection commands:

```bash
docker compose -f srcs/docker-compose.yml logs --tail=100
docker compose -f srcs/docker-compose.yml logs -f wordpress
docker compose -f srcs/docker-compose.yml exec nginx nginx -t
```

## Storage and initialization

| Data | Host directory | Container directory |
| --- | --- | --- |
| WordPress files | `/home/hdazia/data/wordpress` | `/var/www/html` |
| MariaDB files | `/home/hdazia/data/mariadb` | `/var/lib/mysql` |

The Compose volumes use the local driver with bind options. Removing a volume definition does not erase files in these host directories.

Initialization guards differ by service:

- MariaDB checks whether its database directory exists.
- WordPress checks for `wp-config.php`.
- NGINX uses `/etc/.firstrun` to guard certificate generation.

Changing a password file alone does not update credentials already stored in MariaDB or WordPress. Container rebuilds also keep bind-mounted data; manage existing credentials through the relevant service.

## Design choices

| Comparison | Choice in this project |
| --- | --- |
| Virtual machines vs containers | Containers share the host kernel; the project can run inside a Linux VM |
| Secrets vs environment variables | Passwords enter as mounted files; usernames and domain settings use `srcs/.env` |
| Host vs bridge networking | A custom bridge provides service-name discovery; published ports allow host access |
| Named volumes vs bind mounts | Named Compose volumes point to explicit host directories through bind options |

## Troubleshooting

- **Redis Dockerfile not found:** apply the filename workaround in the quick start.
- **Missing secret or environment file:** create all five password files and `srcs/.env`, then rerun the Compose configuration check.
- **Site does not resolve:** check your hosts entry, VM IP, and the NGINX `server_name`.
- **Container starts but the site is unavailable:** inspect WordPress and MariaDB logs. Compose startup ordering does not guarantee service readiness.
- **Fresh-looking containers still use old data:** inspect the bind-mounted host directories; rebuilding does not reset their contents.

## Repository layout

```text
Inception42/
├── README.md
├── DEV_DOC.md
├── USER_DOC.md
├── makefile
└── srcs/
    ├── docker-compose.yml
    └── requirements/
        ├── nginx/
        ├── wordpress/
        ├── mariadb/
        └── bonus/
            ├── Adminer/
            ├── cadivsor/
            ├── ftp/
            ├── redis/
            └── static_site/
```

Create `srcs/.env` and the root `secrets/` directory locally; they are not included in the tracked tree. The `cadivsor` directory spelling matches the repository.

## Resources and AI usage

- [Docker documentation](https://docs.docker.com/)
- [Docker Compose reference](https://docs.docker.com/reference/compose-file/)
- [NGINX documentation](https://nginx.org/en/docs/)
- [WP-CLI commands](https://developer.wordpress.org/cli/commands/)
- [MariaDB documentation](https://mariadb.com/kb/en/)
- [Redis documentation](https://redis.io/docs/)

AI assisted with writing and structuring this README. Build commands, service configuration, paths, and initialization behavior were checked against the repository files.
