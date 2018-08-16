1) Download and instal Let´s Encrypt

> sudo mkdir /opt/bitnami/letsencrypt
> cd /opt/bitnami/letsencrypt
> sudo wget https://dl.eff.org/certbot-auto
> sudo chmod a+x ./certbot-auto
> sudo ./certbot-auto

2) Generate a Let´s Encrypt Certificate for Domain

> sudo /opt/bitnami/ctlscript.sh stop
> cd /opt/bitnami/letsencrypt
> sudo ./certbot-auto certonly --standalone -d DOMAIN

3) Step 3 (change the domain to your domain)

> sudo mv /opt/bitnami/apache2/conf/server.crt /opt/bitnami/apache2/conf/server.crt.old
> sudo mv /opt/bitnami/apache2/conf/server.key /opt/bitnami/apache2/conf/server.key.old
> sudo mv /opt/bitnami/apache2/conf/server.csr /opt/bitnami/apache2/conf/server.csr.old
> sudo ln -s /etc/letsencrypt/live/DOMAIN/privkey.pem /opt/bitnami/apache2/conf/server.key
> sudo ln -s /etc/letsencrypt/live/DOMAIN/fullchain.pem /opt/bitnami/apache2/conf/server.crt
> sudo chown root:root /opt/bitnami/apache2/conf/server*
> sudo chmod 600 /opt/bitnami/apache2/conf/server*
> sudo /opt/bitnami/ctlscript.sh start