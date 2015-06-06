##Boot2Docker

if problems:

```boot2docker delete```

```boot2docker init```

```boot2docker start```

```eval "$(boot2docker shellinit)"```

Get the IP:

```boot2docker ip```

Enter in boot2docker

```boot2docker ssh```

Inside boot2docker enter in a process.

```docker exec -it CONTAINER_NAME /bin/bash```

##Docker

List docker process running:

```docker ps```

List images in the system:

```docker images```

Build a docker file:

``` docker build -t jesus/nginx_test .```

Run an image:

```docker run -d --name nginx -p 80:80 -v ~/test/tutum-docker-nginx/sites-enabled/:/etc/nginx/sites-enabled/ -v ~/test/tutum-docker-nginx/app/:/app/ jesus/nginx_test```

--name name for easy handleling
-v is the volumes to mount (host:guest)
-p is the ports to match (host:guest)

Stop a process:

```docker stop NAME```