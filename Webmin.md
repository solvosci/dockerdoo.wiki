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