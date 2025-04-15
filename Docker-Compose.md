# Docker Compose

## Install Docker Compose

First, you have to install [docker-compose](https://docs.docker.com/compose/), this will install Docker.

```bash
sudo apt install docker-compose
```
## Create the Main Folder

```bash
mkdir dockerdoo
cd dockerdoo
```
## Clone Production or Test Instance

We use this version, as it's configured to our needs and creates an Odoo image from scratch (you'll see the difference [later](https://github.com/solvosci/dockerdoo/wiki#dockerfile-vs-image)).

```bash
git clone -b $Version https://github.com/solvosci/dockerdoo $instance-prod
```

Replace `$Version` with the Odoo version (e.g., `17.0`). `$instance` is usually the company name, followed by `-prod` or `-test`, depending on the environment.

## Edit the .env File

Before running Docker Compose, you should review the `.env` file, which sets most variables used in this project.

```bash
nano .env
```

Update the following variables:

```env
WORKERS=4
ADMIN_PASSWORD=$new_password
DBFILTER=^$instance.*$
```

> ⚠️ The next variable should **only** be updated when [Nginx](https://nginx.org/) is fully configured as shown [here](https://github.com/solvosci/dockerdoo/wiki#install--configure-nginx):

```env
PROXY_MODE=True
```

## Recommended Ports

| Environment | HTTP | Gevent | PostgreSQL |
|-------------|------|--------|------------|
| Production  | 8169 | 8172   | 54321      |
| Test        | 8269 | 8272   | 54322      |

## Build Docker Image and Start Container

```bash
sudo docker-compose up -d
```

If you encounter dependency issues related to `wheel`, edit the Dockerfile and add the following at line 116:

```dockerfile
RUN pip install --upgrade pip setuptools wheel
```

Then run the previous command again.

## Check Installation

Visit your server's `$IP_or_VMName` on port `8169` in a browser. If the database creation screen shows up, it worked.

## Database Setup

- **Master password:** as defined in `.env`
- **Database name:** `$instance`
- **Email:** `admin`
- **Password:** `$new_password`


## Clone Custom Modules

We usually use [`web_responsive`](https://github.com/OCA/web/tree/17.0/web_responsive) from the [OCA](https://odoo-community.org/). Be sure you're root to access:

```bash
cd /var/lib/docker/volumes/${instance}_odoo_modules/_data
git clone -b $version https://github.com/$OWNER/$REPO
exit
```

## Final Steps

- Configure languages in Odoo
- Install required modules
- Customize environment as needed

