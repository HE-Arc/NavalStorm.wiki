on met le contenu du git dans le dossier /www/app, qui contient alors les dossier frontend_vuejs et navalstorm (qui est le projet django)

il faut donner les droits au dossier, faire un venv puis installer tout dans le venv

On se rend dans le dossier frontend et on exécute npm run build, ce qui crée un dossier dist sour /frontend_vuejs.

On modifie le fichier /var/www/config/nginx.conf comme suit : 

````
# Nginx configuration
# -------------------
# vim: set ft=nginx:
#

map $http_upgrade $connection_upgrade {
    default Upgrade;
    ''      close;
}

upstream uwsgi {
    server unix:/tmp/uwsgi.sock fail_timeout=0;
}


server {
    listen 80;
    server_name _;

    client_max_body_size 4G;

    root /var/www/app/frontend_viewjs/dist;

    access_log /var/www/logs/access.log;
    error_log /var/www/logs/error.log;

    index index.html index.htm;

    # WebSocket
    location /ws {
        proxy_pass http://uwsgi;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;

        # WebSocket proxy.
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $http_connection;
    }

    location / {#frontend
        alias /var/www/app/frontend_vuejs/dist/;
    }

    location /api { # Backend
        try_files $uri @wsgi;
    }


    location @wsgi {
        rewrite ^/api/(.*) /$1 break;
        uwsgi_pass uwsgi;
        include uwsgi_params;
````


On modifie le fichier /var/www/config/uwsgi.ini comme suit :  

````
[uwsgi]
plugin=python3

; Socket must be writable by nginx.
socket=/tmp/uwsgi.sock
chmod-socket=777
uid=www-data
gid=www-data

; Environment variables from the container.
envdir=/etc/container_environment
; Application should exist within a virtualenv.
chdir=/var/www/app/navalstorm
virtualenv=/var/www/app/venv
module=navalstorm.wsgi:application


; Logging
logto=/var/www/logs/uwsgi.log
logfile-chown=poweruser:poweruser
logfile-chmod=640

````

Ensuite on restart les deux services :  

sudo sv restart uwsgi


### POUR START UWSGI il faut faire  :  ```sudo uwsgi --ini /var/www/config/uwsgi.ini --daemonize /var/www/logs/nStrom.log``` 

=> Sinon on ne start pas en daemon

sudo sv restart nginx


pour npm install si erreur: 
sudo npm install --unsafe-perm -g node-sass

pour la db : 
$ mysql --host $MYSQL_HOST --user $GROUPNAME --password

faire correspondre avec le .env

pour run uwsgi il faut :  ```sudo uwsgi --ini /var/www/config/uwsgi.ini```


*Important !  il faut bien installer tout avec le requirements.txt ! ! !*