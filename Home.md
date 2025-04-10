<h1>Odoo Installation with Docker</h1>

<h2>Install Docker Compose</h2>
<pre><code>
sudo apt install docker-compose
</code></pre>

<h2>Create the Main Folder</h2>
<pre><code>
mkdir dockerdoo
cd dockerdoo
</code></pre>

<h2>Clone Production or Test Instance</h2>
<pre><code>
git clone -b $Version https://github.com/solvosci/dockerdoo $instance-prod
</code></pre>
<p>Replace <code>$Version</code> with the Odoo version (e.g., 17.0). <code>$instance</code> is the company name, followed by <code>-prod</code> or <code>-test</code>, depending on the environment.</p>

<h2>Edit the .env File</h2>
<pre><code>
nano .env
</code></pre>

<p>Update the following variables:</p>
<pre><code>
WORKERS=4
ADMIN_PASSWORD=$new_password
DBFILTER=^$instance.*$
PROXY_MODE=True
</code></pre>

<h3>Recommended Ports</h3>
<ul>
<li>Production: 8169 (http), 8172 (gevent), 54321 (PostgreSQL)</li>
<li>Test: 8269, 8272, 54322</li>
</ul>

<h2>Build Docker Image and Start Container</h2>
<pre><code>
sudo docker-compose up -d
</code></pre>

<p>If you encounter dependency issues, edit the Dockerfile and add the following at line 116:</p>
<pre><code>
RUN pip install --upgrade pip setuptools wheel
</code></pre>

<h2>Check Installation</h2>
<p>Visit your server's IP on port 8169 in a browser. If the database creation screen shows up, it worked.</p>

<h3>Database Setup</h3>
<ul>
<li>Master password: as in .env</li>
<li>Database name: <code>$instance</code></li>
<li>Email: <code>admin</code></li>
<li>Password: <code>$new_password</code></li>
</ul>

<h1>Optional: Install Webmin</h1>

<h2>Switch to Root</h2>
<pre><code>
sudo -i
</code></pre>

<h2>Install Webmin</h2>
<pre><code>
wget -qO- http://www.webmin.com/jcameron-key.asc | gpg --dearmor -o /usr/share/keyrings/webmin.gpg
nano /etc/apt/sources.list.d/webmin.list
</code></pre>
<p>Add:</p>
<pre><code>
deb [signed-by=/usr/share/keyrings/webmin.gpg] http://download.webmin.com/download/repository sarge contrib
</code></pre>

<pre><code>
apt update
apt install webmin
</code></pre>

<h2>Access Webmin</h2>
<p>From browser:</p>
<pre><code>
https://localhost:10000
</code></pre>

<p>From another machine (SSH tunnel):</p>
<pre><code>
ssh -L 10000:$ip_or_vm:10000 -N $user
</code></pre>

<h2>Clone Custom Modules</h2>
<pre><code>
cd /var/lib/docker/volumes/${instance}_odoo_modules/_data
git clone -b $version https://github.com/$OWNER/$REPO
</code></pre>

<h3>Restart Odoo</h3>
<pre><code>
exit
sudo docker-compose down
sudo docker-compose up -d
</code></pre>

<h1>Install & Configure Nginx</h1>

<h2>Install Nginx</h2>
<pre><code>
sudo -i
apt install nginx
</code></pre>

<h2>Create Site Config</h2>
<pre><code>
nano /etc/nginx/sites-available/odoo
</code></pre>

<p>Paste the following:</p>

<pre><code>
# odoo server
upstream odoo {
    server 127.0.0.1:8169;
}
upstream odoochat {
    server 127.0.0.1:8172;
}
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name $ip_or_vm;
    proxy_read_timeout 720s;
    proxy_connect_timeout 720s;
    proxy_send_timeout 720s;
    client_max_body_size 128M;
    large_client_header_buffers 16 32k;

    access_log /var/log/nginx/odoo.access.log;
    error_log /var/log/nginx/odoo.error.log;

    location /websocket {
        proxy_pass http://odoochat;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header X-Forwarded-Host $http_host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;

        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";
    }

    location / {
        proxy_set_header X-Forwarded-Host $http_host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_redirect off;
        proxy_pass http://odoo;

        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";
    }

    gzip_types text/css text/scss text/plain text/xml application/xml application/json application/javascript;
    gzip on;
}
</code></pre>

<h2>Enable the Site</h2>
<pre><code>
rm /etc/nginx/sites-enabled/default
ln -s /etc/nginx/sites-available/odoo /etc/nginx/sites-enabled/
</code></pre>

<h2>Set Proxy Mode</h2>
<pre><code>
nano .env
</code></pre>
<pre><code>
PROXY_MODE=True
</code></pre>

<h2>Restart Odoo and Nginx</h2>
<pre><code>
sudo docker-compose down
sudo docker-compose up -d

systemctl restart nginx.service
</code></pre>

<p>If Nginx fails, check:</p>
<pre><code>
systemctl status nginx.service
</code></pre>

<p>Note: if <code>cookie_flags</code> fails on Nginx 1.18, remove the line (requires Nginx 1.19+).</p>

<h2>Allow Port 80 (UFW)</h2>
<pre><code>
ufw status
ufw allow 80/tcp
</code></pre>

<h1>Final Steps</h1>
<ul>
<li>Configure languages in Odoo</li>
<li>Install required modules</li>
<li>Customize environment as needed</li>
</ul>

<h1>Dockerfile vs Image</h1>

<h2>Using Dockerfile (Recommended)</h2>
<pre><code>
services:
  odoo:
    # image: iterativodo/dockerdoo:${ODOO_VERSION}
    build:
      context: .
      dockerfile: Dockerfile
    env_file: .env
</code></pre>

<ul>
<li>Full control of image</li>
<li>Add dependencies</li>
<li>Recommended for consistent environments</li>
</ul>

<h2>Using Prebuilt Image</h2>
<pre><code>
services:
  odoo:
    image: iterativodo/dockerdoo:${ODOO_VERSION}
    # build:
    #   context: .
    #   dockerfile: Dockerfile
    env_file: .env
</code></pre>

<p>Use when:</p>
<ul>
<li>No internet access</li>
<li>Quick demo needed</li>
</ul>

<h2>Recommendation</h2>
<p>Use Dockerfile unless in restricted environments or demos. Toggle in <code>docker-compose.yml</code> by commenting/uncommenting the relevant lines.</p>

<h1>TODO List</h1>
<ul>
<li>External Nginx setup</li>
<li>Let's Encrypt integration</li>
<li>Future log management improvements</li>
</ul>

