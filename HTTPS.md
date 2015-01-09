It is highly recommended to serve teamwall via HTTPS (mainly for security reasons).

This can be easily done using [Nginx](http://nginx.org/en/) as a reverse-proxy.

The following snippet provides a simple example of a `nginx.conf` file serving teamwall via HTTPS.

~~~nginx
worker_processes 32;

http {

    map $http_upgrade $connection_upgrade {
        default upgrade;
        '' close;
    }

    upstream websocket {
        server 127.0.0.1:3000;
    }

    server {
        listen 443 ssl;

        ssl on;
        ssl_certificate /Users/benjamin/projects/teamwall/server.crt;
        ssl_certificate_key /Users/benjamin/projects/teamwall/server.key;

         location / {
            proxy_pass  http://127.0.0.1:3000;
            proxy_set_header Host $http_host;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "Upgrade";
        }
    }
}
events { 
    worker_connections 1024; 
}
~~~