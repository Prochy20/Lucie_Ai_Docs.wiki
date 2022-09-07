## Vytvoření zástupce pro config hostu
- https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04

```
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
```

## Host config

```
server {
        listen 80;
        listen [::]:80;

        root /var/www/example.com/html;
        index index.html index.htm index.nginx-debian.html;

        server_name example.com www.example.com;

        location / {
                try_files $uri $uri/ =404;
        }
}
```

## Certbot získání certifikátu
- https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04

```
sudo certbot --nginx -d example.com -d www.example.com
```

## Nastavení basic auth
- https://www.cloudsavvyit.com/1355/how-to-setup-basic-http-authentication-on-nginx/

Přihlašovací údaje:
```
Username: kreten
Password: online
```

