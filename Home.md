<h1>Odoo Installation with Docker</h1>

<h2>Install Docker Compose</h2>
<p>First, you have to install <a href="https://docs.docker.com/compose/">docker-compose</a>, this will install docker. 
<pre><code>sudo apt install docker-compose</code></pre>

<h2>Create the Main Folder</h2>
<pre><code>mkdir dockerdoo
cd dockerdoo</code></pre>

<h2>Clone Production or Test Instance</h2>
<p>We use this version, as is configured to our needs and creates an odoo image from scratch (you'll see the diference <a href="https://github.com/solvosci/dockerdoo/wiki#dockerfile-vs-image">later</a>)</p>
<pre><code>git clone -b $Version https://github.com/solvosci/dockerdoo $instance-prod</code></pre>
<p>Replace <code>$Version</code> with the Odoo version (e.g., 17.0). <code>$instance</code> usually is the company name, followed by <code>-prod</code> or <code>-test</code>, depending on the environment.</p>

<h2>Edit the .env File</h2>
<p>Before running the compose you should evaluate the <code>.env</code> file, which sets most variables used in this project.</p>
<pre><code>nano .env</code></pre>

<p>Update the following variables:</p>
<pre><code>WORKERS=4
ADMIN_PASSWORD=$new_password
DBFILTER=^$instance.*$</code></pre>
<p>Keep in mind, that next variable, only should be updated when <a href="https://nginx.org/">Nginx<a> is fully configurated as we do it <a href="https://github.com/solvosci/dockerdoo/wiki#install--configure-nginx">here<a>.</p>
<pre><code>PROXY_MODE=True</code></pre>

<h3>Recommended Ports</h3>
<table>
  <thead>
    <tr>
      <th>Environment</th>
      <th>HTTP</th>
      <th>Gevent</th>
      <th>PostgreSQL</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Production</td>
      <td>8169</td>
      <td>8172</td>
      <td>54321</td>
    </tr>
    <tr>
      <td>Test</td>
      <td>8269</td>
      <td>8272</td>
      <td>54322</td>
    </tr>
  </tbody>
</table>

<h2>Build Docker Image and Start Container</h2>
<pre><code>sudo docker-compose up -d</code></pre>

<p>If you encounter dependency issues related with wheel, edit the Dockerfile and add the following at line 116 and run previous command again:</p>
<pre><code>RUN pip install --upgrade pip setuptools wheel</code></pre>

<h2>Check Installation</h2>
<p>Visit your server's $IP_or_VMName on port 8169 in a browser. If the database creation screen shows up, it worked.</p>

<h3>Database Setup</h3>
<ul>
<li>Master password: as in <code>.env</code></li>
<li>Database name: <code>$instance</code></li>
<li>Email: <code>admin</code></li>
<li>Password: <code>$new_password</code></li>
</ul>

<h1>Optional: Install Webmin</h1>
<p>We'll use <a href="https://webmin.com/">Webmin</a> as it makes our work easier by having visual files and the capability to edit Nginx archives on the fly.</p>
<h2>Switch to Root</h2>
<pre><code>sudo -i</code></pre>

<h2>Install Webmin</h2>
<pre><code>wget -qO- http://www.webmin.com/jcameron-key.asc | gpg --dearmor -o /usr/share/keyrings/webmin.gpg
nano /etc/apt/sources.list.d/webmin.list</code></pre>
<p>Add:</p>
<pre><code>deb [signed-by=/usr/share/keyrings/webmin.gpg] http://download.webmin.com/download/repository sarge contrib</code></pre>

<pre><code>apt update
apt install webmin</code></pre>

<h2>Access Webmin</h2>
<p>From browser:</p>
<p>To acces Webmin the <code>user/password</code> are the same of the machine's user.
<pre><code>https://localhost:10000</code></pre>

<p>To use Webmin from another machine previously, you have to configure like this (SSH tunnel):</p>
<pre><code>ssh -L 10000:$ip_or_vm:10000 -N $user</code></pre>

<h2>Clone Custom Modules</h2>
<p>Now it's the moment to clone repositories, we usually use <code><a href="https://github.com/OCA/web/tree/17.0/web_responsive">web_responsive</a></code> that it's an addon from <a href="https://odoo-community.org/">OCA<a>, so your first repo should be <a href="https://github.com/OCA/web/">/OCA/web</a>. Remember that you have to be root to acces <code>/var/lib/docker/</code></p>
<pre><code>cd /var/lib/docker/volumes/${instance}_odoo_modules/_data
git clone -b $version https://github.com/$OWNER/$REPO
exit</code></pre>

<h3>Restart Odoo</h3>
<p>Check if all repos and addons you need are visible on Odoo by restarting it and Update Addon List</p>
<pre><code>sudo docker-compose down
sudo docker-compose up -d</code></pre>

<h1>Install & Configure Nginx</h1>
<p>Here we'll do a basic Nginx configuration, to use Port 80</p>
<h2>Install Nginx</h2>
<pre><code>sudo -i
apt install nginx</code></pre>

<h2>Create Site Config</h2>
<p>First, remove de default archive (with Webmin or by command), and create one called <code>odoo-80</code></p>
<pre><code>rm /etc/nginx/sites-available/default
nano /etc/nginx/sites-available/odoo</code></pre>

<p>Paste the following (you must change <code>server name</code> with the ip or VM name):</p>

<pre><code># odoo server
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
<p>Again, remove the default archive and create a symbolic link with the one created before</p>
<pre><code>rm /etc/nginx/sites-enabled/default
ln -s /etc/nginx/sites-available/odoo-80 /etc/nginx/sites-enabled/odoo-80</code></pre>

<h2>Set Proxy Mode</h2>
<p>Now, it's moment to end <code>.env</code> configuration we talked <a href="https://github.com/solvosci/dockerdoo/wiki#edit-the-env-file">before</a>.</p>
<pre><code>nano .env
PROXY_MODE=True</code></pre>

<h2>Restart Odoo and Nginx</h2>
<pre><code>sudo docker-compose down
sudo docker-compose up -d
systemctl restart nginx.service</code></pre>

<p>If Nginx fails, check:</p>
<pre><code>systemctl status nginx.service</code></pre>

<p>Note: If you follow <a href="https://www.odoo.com/documentation/17.0/administration/on_premise/deploy.html#https">Odoo's configuration system<a> and <code>cookie_flags</code> fails, check first if Nginx version is 1.18 and remove next lines (requires Nginx 1.19+).</p>
<pre><code>proxy_cookie_flags session_id samesite=lax secure;  # requires nginx 1.19.8</code></pre>

<h2>Allow Port 80 (UFW)</h2>
<p>After all configuration, it's time to check if it works on port 80 by putting the <code>server name</code> on your search browser and see if Odoo is active, if it doesn´t, check <code>ufw</code> and allow <code>80/tcp</code> 
<pre><code>sudo ufw status
sudo ufw allow 80/tcp</code></pre>

<h1>Final Steps</h1>
<ul>
<li>Configure languages in Odoo</li>
<li>Install required modules</li>
<li>Customize environment as needed</li>
</ul>

<h1>Dockerfile vs Image</h1>

<h2>Using Dockerfile (Recommended)</h2>
<pre><code>services:
  odoo:
    # image: iterativodo/dockerdoo:${ODOO_VERSION}
    build:
      context: .
      dockerfile: Dockerfile
    env_file: .env</code></pre>

<ul>
<li>Full control of image</li>
<li>Add dependencies</li>
<li>Recommended for consistent environments</li>
</ul>

<h2>Using Prebuilt Image</h2>
<pre><code>services:
  odoo:
    image: iterativodo/dockerdoo:${ODOO_VERSION}
    # build:
    #   context: .
    #   dockerfile: Dockerfile
    env_file: .env</code></pre>

<p>Use when:</p>
<ul>
<li>Having internet restricted/limited</li>
<li>Quick demo needed</li>
</ul>

<h2>Recommendation</h2>
<p>Use Dockerfile unless in restricted environments or demos. Toggle in <code>docker-compose.yml</code> by commenting/uncommenting the relevant lines.</p>

<h1>TODO List</h1>
<ul>
<li>External Nginx setup (here are the basis)</li>
<li>Let's Encrypt integration</li>
<li>Future log management improvements</li>
</ul>

