# NetBox Snap Package

[![Get it from the Snap Store](https://snapcraft.io/en/dark/install.svg)](https://snapcraft.io/community-netbox)

A self-contained [snap](https://snapcraft.io/) package for
[NetBox](https://github.com/netbox-community/netbox).

This snap packages the NetBox application and Gunicorn web server.
**PostgreSQL and Redis are required** but managed outside the snap so you
can use your existing infrastructure.

## Prerequisites

NetBox needs a PostgreSQL database and a Redis server. Install them any
way you like (system packages, Docker, managed service, etc.).

> The Quick Start below uses the known password `netbox` for a single-host
> test only. Use a unique password in both PostgreSQL and Snap settings for
> production or any database reachable by untrusted hosts.

```bash
sudo apt install postgresql redis-server

sudo -u postgres createuser netbox
sudo -u postgres psql -c "ALTER ROLE netbox WITH PASSWORD 'netbox';"
sudo -u postgres createdb --owner=netbox netbox
```

## Quick Start

```bash
sudo snap install community-netbox

# Quick Start uses the PostgreSQL test password `netbox`.
sudo snap set community-netbox db.host=localhost db.port=5432 \
  db.name=netbox db.user=netbox db.password=netbox
sudo snap set community-netbox redis.host=localhost redis.port=6379

sudo snap restart community-netbox
```

On first startup, NetBox applies database migrations and collects static
files before it can serve requests. Follow the web service log and wait for
`NetBox initialization complete.` before creating the administrator:

```bash
sudo snap logs -f community-netbox.netbox-web
```

Stop following the log with `Ctrl+C` after the completion message, then run:

```bash
sudo community-netbox.manage createsuperuser
```

Open [http://localhost:8080](http://localhost:8080) and enjoy!

## Configuration

All settings are exposed via `snap set` / `snap get`:

### Database (PostgreSQL)

| Key           | Default     | Description           |
|---------------|-------------|-----------------------|
| `db.host`     | `localhost` | PostgreSQL host       |
| `db.port`     | `5432`      | PostgreSQL port       |
| `db.name`     | `netbox`    | Database name         |
| `db.user`     | `netbox`    | Database user         |
| `db.password` | *(empty)*   | PostgreSQL password for `db.user` |

> The snap default is empty. When PostgreSQL requires password authentication,
> set this to the role's password; the Quick Start's `netbox` value is for
> single-host testing only.

### Cache & Queue (Redis)

| Key              | Default     | Description       |
|------------------|-------------|-------------------|
| `redis.host`     | `localhost` | Redis host        |
| `redis.port`     | `6379`      | Redis port        |
| `redis.password` | *(empty)*   | Redis password    |

### Web Server

| Key         | Default | Description        |
|-------------|---------|------------------  |
| `http.port` | `8080`  | NetBox listen port |

Example: 

```bash
sudo snap set community-netbox http.port=9090
sudo snap restart community-netbox

sudo snap get community-netbox
```

### Advanced Settings

The full NetBox configuration file is at:

```
/var/snap/community-netbox/common/config/configuration.py
```

Edit it to change `ALLOWED_HOSTS`, authentication backends, email, plugins,
or any other [NetBox setting](https://docs.netbox.dev/en/stable/configuration/).

> **Note:** Running `snap set community-netbox …` regenerates this file. If you need
> persistent hand-edits, make your changes *after* the last `snap set` call,
> or manage the file entirely yourself.

## Architecture

The snap runs two daemon services:

| Service                  | Description                       |
|--------------------------|-----------------------------------|
| `community-netbox.netbox-web`      | Gunicorn WSGI server (NetBox UI)  |
| `community-netbox.netbox-rqworker` | Background task worker (RQ)       |

Both start automatically after installation. On each start the web service
runs database migrations and collects static files so upgrades are seamless.

## Management Commands

```bash
sudo community-netbox.manage createsuperuser       # Create admin user
sudo community-netbox.manage migrate               # Run migrations manually
sudo community-netbox.manage nbshell               # Interactive NetBox shell
sudo community-netbox.manage dumpdata --format json # Export data
sudo community-netbox.manage loaddata fixture.json  # Import data
```

## Data Locations

| Path | Contents |
|------|----------|
| `/var/snap/community-netbox/common/config/`  | Configuration files |
| `/var/snap/community-netbox/common/media/`   | Uploaded files |
| `/var/snap/community-netbox/common/reports/` | Custom reports |
| `/var/snap/community-netbox/common/scripts/` | Custom scripts |
| `/var/snap/community-netbox/common/static/`  | Collected static files |

## Service Management

```bash
sudo snap services community-netbox                     # Status
sudo snap restart community-netbox                      # Restart all
sudo snap logs community-netbox.netbox-web              # View logs
sudo snap stop community-netbox.netbox-rqworker         # Stop worker
```

## Building from Source

```bash
sudo snap install snapcraft --classic
cd netbox-snap/
snapcraft
sudo snap install community-netbox_*.snap --dangerous
```

## License

NetBox is released under the
[Apache 2.0 License](https://github.com/netbox-community/netbox/blob/main/LICENSE.txt).
