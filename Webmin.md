## Webmin

We'll use [Webmin](https://webmin.com/) to make our work easier by having visual files and the capability to edit Nginx archives on the fly.

## Switch to Root

```bash
sudo -i
```

## Install Webmin

```bash
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
sudo sh webmin-setup-repo.sh
```

Then install:

```bash
sudo apt-get install webmin --install-recommends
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