It is highly recommended to serve teamwall via HTTPS (mainly for security reasons).

This can be easily done using [Nginx](http://nginx.org/en/) as a reverse-proxy.

The following snippet provides a simple example of a `nginx.conf` file serving teamwall via HTTPS.

~~~nginx
worker_processes 32;
http {
    server {
        listen 443 ssl;

        ssl on;
        ssl_certificate /path/to/certificate/server.crt;
        ssl_certificate_key /path/to/certificate/server.key;

         location / {
            # teamwall is served on port 3000
            proxy_pass  http://127.0.0.1:3000/;
            proxy_set_header Host $http_host;
        }
    }
}
events { 
    worker_connections 1024; 
}
~~~