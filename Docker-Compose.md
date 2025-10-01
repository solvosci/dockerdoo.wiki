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
mkdir erp
cd erp
```
## Clone Production or Test Instance

We use this version, as it's configured to our needs and creates an Odoo image from scratch (you'll see the difference [later](Dockerfile-vs-Image)).

```bash
git clone -b $Version(main) https://github.com/iterativo-git/dockerdoo erp_prod(_test)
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
DBFILTER=^erp_$instance.*$
```

> ⚠️ The next variable should **only** be updated when [[Nginx]]:

```env
PROXY_MODE=True
```

## Recommended Ports

```bash
nano docker-compose.yml
```

| Environment | HTTP | Gevent | PostgreSQL |
|-------------|------|--------|------------|
| Production  | 8169 | 8172   | 54321      |
| Test        | 8269 | 8272   | 54322      |

```env
odoo:
    ports:
        - 8169:8069
        - 8172:8072
db:
    ports:
        - 54321:5432
```

## Build Docker Image and Start Container
> ⚠️ Before this, go to line 117 and put `RUN pip3 install --upgrade setuptools`. It prevents zope.event error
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

## Create Custom Delegated Directory

Edit docker-compose.yml to indicate the new, more convenient location for working with the repositories:

`nano docker-compose.yml`

```env
odoo:
     volumes:
      # Host paths (.ssh configuration)
      - ~/.ssh/:/opt/odoo/.ssh/:cached
      - ./custom:${ODOO_EXTRA_ADDONS}:delegated
      # Named volumes
      - odoo-data:${ODOO_DATA_DIR}
      - odoo-testlogs:${ODOO_LOGS_DIR}
      # - odoo-modules:${ODOO_EXTRA_ADDONS}
```


## Clone Custom Modules
Gitaggregator will be used to clone repositories. To do this, first create a new virtual environment within the custom folder to use Gitaggregator. Once created, install it:

`pip install git-aggregator`

Next, create a file called repos.yaml with the following syntax:

```env
./account-analytic:
    remotes:
        oca: https://github.com/OCA/account-analytic.git
    merges:
        - oca 17.0
./product_attribute:
    remotes:
        oca: https://github.com/OCA/product-attribute.git
    merges:
        - oca 17.0
        - oca refs/pull/105/head
        - oca refs/pull/106/head
```
The following command would be executed:
`gitaggregate -c repos.yaml`

Check that all repos where installed"
## Final Steps

- Configure languages in Odoo
- Install required modules
- Customize environment as needed

