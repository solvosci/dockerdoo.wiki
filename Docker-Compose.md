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

We use this version, as it's configured to our needs and creates an Odoo image from scratch (you'll see the difference [later](Dockerfile-vs-Image)).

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


## Clone Custom Modules
You have two options to install, one by one, or by using one script. 
For the first mode we'll use from [OCA](https://odoo-community.org/) the [`web`](https://github.com/OCA/web/) repo, as we usually install this to use [`web_responsive`](https://github.com/OCA/web/tree/17.0/web_responsive). Be sure you're root to access:

```bash
cd var/lib/docker/volumes/${instance}_odoo_modules/_data
git clone -b $version https://github.com/$OWNER/$REPO
exit
```
If you have only a few repos, maybe you can use this option, but it is not the case, we recommend using the next script and add the repos on `repos.conf` file:

First create files in `var/lib/docker/volumes/${instance}_odoo_modules/_data` with `nano`:

* repos.conf
```ini
version=$ver.0

[$org_name_1] #Solvosci
repos=$repo_1,$repo_2,$repo_3

[$org_name_1] #OCA
repos=$repo_1,$repo_2,$repo_3
```
* clone_repos.sh

```bash
#!/bin/bash
CONFIG_FILE="repos.conf"
GLOBAL_VERSION=""

add_repo() {
    org=$1
    repo=$2
    ver=$3
    if [ ! -d "$repo" ]; then
        echo "Cloning ${repo} from ${org}..."
        git clone -b "$ver" "https://github.com/${org}/${repo}.git"
        echo "Done!"
    else
        echo "${repo} already exists, skipping..."
    fi
}

current_org=""
while IFS= read -r line || [[ -n "$line" ]]; do
    [[ "$line" =~ ^\#.*$ || -z "$line" ]] && continue

    if [[ "$line" =~ ^version=(.*)$ ]]; then
        GLOBAL_VERSION="${BASH_REMATCH[1]}"
    elif [[ "$line" =~ ^\[(.*)\]$ ]]; then
        current_org="${BASH_REMATCH[1]}"
    elif [[ "$line" =~ ^repos=(.*)$ ]]; then
        IFS=',' read -ra repo_list <<< "${BASH_REMATCH[1]}"
        for repo in "${repo_list[@]}"; do
            add_repo "$current_org" "$repo" "$GLOBAL_VERSION"
        done
    fi
done < "$CONFIG_FILE"
```

* Make this script executable and run it
> Remember be in root
```bash
chmod +x clone_repos.sh
./clone_repos.sh
```

Check that all repos where installed, you can run it again and it will say "$repo already exists, skipping..."
## Final Steps

- Configure languages in Odoo
- Install required modules
- Customize environment as needed

