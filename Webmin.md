## Webmin

We'll use [Webmin](https://webmin.com/) to make our work easier by having visual files and the capability to edit Nginx archives on the fly.

## Switch to Root

```bash
sudo -i
```

## Install Webmin

```bash
wget -qO- http://www.webmin.com/jcameron-key.asc | gpg --dearmor -o /usr/share/keyrings/webmin.gpg
nano /etc/apt/sources.list.d/webmin.list
```

Add this line:

```text
deb [signed-by=/usr/share/keyrings/webmin.gpg] http://download.webmin.com/download/repository sarge contrib
```

Then install:

```bash
apt update
apt install webmin
```

## Access Webmin

To access Webmin:

```bash
https://localhost:10000
```

Use the same system `user/password`.

To use Webmin remotely:

```bash
ssh -L 10000:$ip_or_vm:10000 -N $user
```

## Clone Custom Modules

We usually use [`web_responsive`](https://github.com/OCA/web/tree/17.0/web_responsive) from the [OCA](https://odoo-community.org/). Be sure you're root to access:

```bash
cd /var/lib/docker/volumes/${instance}_odoo_modules/_data
git clone -b $version https://github.com/$OWNER/$REPO
exit
```

### Restart Odoo

```bash
sudo docker-compose down
sudo docker-compose up -d