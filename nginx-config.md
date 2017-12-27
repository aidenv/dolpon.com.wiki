`server {
        listen 80;
        server_name www.dolpon.com;
       root /data/www/szifree/dolpon.com/web;
       index index.php;

       error_log /data/www/logs/www-dolpon-com.error.log;
       access_log /data/www/logs/www-dolpon-com.access.log;

       location / {
          index index.php;
         try_files $uri @rewriteapp;
        }

       location @rewriteapp {
                rewrite ^(.*)$ /index.php/$1 last;
        }

        location ~ ^/(.*)\.php(/|$) {
                root /data/www/szifree/dolpon.com/web;
                fastcgi_pass 127.0.0.1:9000;
                fastcgi_split_path_info ^(.+\.php)(/.*)$;
                include fastcgi_params;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                fastcgi_param  HTTPS off;
        }


}
`