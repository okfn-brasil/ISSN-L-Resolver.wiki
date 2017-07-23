Ver https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-16-04

etc.

## at server-side

```sh

server {
        server_name api.ok.org.br;

        root   /var/www/api.ok.org.br;
        index  index.php index.html index.htm;

        location / {
                try_files $uri $uri/ @rewriteIt;
                # try_files $uri $uri/ index.php?q=$uri;
        }


        location  @rewriteIt {
                rewrite ^/?(issn|getfrag|trazdia|getdoc)/
                        /resolver.php?$uri  last;
                rewrite ^/?(.*)$
                        /error.php?$1       last;
        }

        location ~ \.php$ {
                try_files $uri =404;
                include /etc/nginx/fastcgi.conf;
                fastcgi_pass unix:/run/php/php7.0-fpm.sock;
        }

        # include snippets/ssl-oficial.news.conf;
} #end server
```