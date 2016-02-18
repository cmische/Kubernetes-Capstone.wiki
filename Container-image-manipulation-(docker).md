# Container image manipulation (docker)

### docker image registries

So when a replication controller .yaml file is made, it has a bit in it that looks like this:

```
      containers:
      - name: php-redis
        image: gcr.io/google_samples/gb-frontend:v3
```

In this case, this says go to the public google container repository, find the repository google_samples, and grab the image gb-frontend out of it, with the tag v3

Tags are basically a way of versioning your image in increments over upgrades, or really just specifiying an image arbitrarily in general.

To get any image to work with kubernetes, it has to be in a repository somewhere. Thus far, I've taken the easy route and deployed my own image to a free repository I created for my own user. 

So I created my own container image (I'll get to that) and uploaded to the docker hub, it created a repository for me to push to, then I can specify it in kubernetes like the following (My user on dockerhub is mischgasm)

```
        image: mischgasm/nginx:v5
```

That explains how repositories work a bit, now for some basic commands

Basic docker commands
----

`docker ps` lists running containers
```
root@kube01:~/kubernetes-1.1.7/examples# docker ps
CONTAINER ID        IMAGE                                                COMMAND                  CREATED             STATUS              PORTS               NAMES
57542a743b1a        gcr.io/google_containers/exechealthz:1.0             "/exechealthz '-cmd=n"   4 days ago          Up 4 days                               k8s_healthz.7ab5a287_kube-dns-v9-ul4fb_kube-system_84acc0d6-cf00-11e5-af23-066e21bab126_e147b3db
069423d87289        gcr.io/google_containers/skydns:2015-10-13-8c72f8c   "/skydns -machines=ht"   4 days ago          Up 4 days                               k8s_skydns.58d4a02a_kube-dns-v9-ul4fb_kube-system_84acc0d6-cf00-11e5-af23-066e21bab126_5bcfe780
ef841f625c36        gcr.io/google_containers/kube2sky:1.11               "/kube2sky -domain=cl"   4 days ago          Up 4 days                               k8s_kube2sky.51466a71_kube-dns-v9-ul4fb_kube-system_84acc0d6-cf00-11e5-af23-066e21bab126_bb1d6e94
07e3f2999990        gcr.io/google_containers/etcd:2.0.9                  "/usr/local/bin/etcd "   4 days ago          Up 4 days                               k8s_etcd.6490bf29_kube-dns-v9-ul4fb_kube-system_84acc0d6-cf00-11e5-af23-066e21bab126_414e9d72
19d3a1ef457e        gcr.io/google_containers/pause:0.8.0                 "/pause"                 4 days ago          Up 4 days                               k8s_POD.2688308a_kube-dns-v9-ul4fb_kube-system_84acc0d6-cf00-11e5-af23-066e21bab126_e77e6133
root@kube01:~/kubernetes-1.1.7/examples#
```

`docker images` shows you locally cached container images

```
root@kube01:~/kubernetes-1.1.7/examples# docker images
REPOSITORY                             TAG                  IMAGE ID            CREATED             SIZE
mischgasm/nginx                        v5                   6a3adc461b07        45 hours ago        134.5 MB
mischgasm/nginx                        v4                   b6a4344373ca        46 hours ago        134.5 MB
nginx                                  latest               69203b7cd029        6 days ago          134.5 MB
kube-build                             build-bdfb31657a     8bb482dff4e1        8 days ago          1.248 GB
kube-build                             cross-1.4.2-1        48195d804146        8 days ago          1.127 GB
hello-world                            latest               690ed74de00f        4 months ago        960 B
gcr.io/google_containers/skydns        2015-10-13-8c72f8c   2927189088d7        4 months ago        40.55 MB
golang                                 1.4.2                e8594e1abd4d        5 months ago        562.9 MB
gcr.io/google_samples/gb-frontend      v3                   c038466384ab        5 months ago        509.7 MB
gcr.io/google_samples/gb-redisslave    v1                   5f026ddffa27        6 months ago        109.5 MB
gcr.io/google_containers/exechealthz   1.0                  951a442c1c75        7 months ago        7.096 MB
gcr.io/google_containers/kube2sky      1.11                 127bcc4fe352        7 months ago        19.17 MB
gcr.io/google_containers/etcd          2.0.9                d5d77b0a1030        10 months ago       12.82 MB
gcr.io/google_containers/pause         0.8.0                bf595365a558        10 months ago       241.7 kB
google/debian                          wheezy               ec496b4bc6e3        12 months ago       88.2 MB
root@kube01:~/kubernetes-1.1.7/examples#
```

`docker rmi <IMAGE ID>` removes an unwanted image from the cache, if it's currently in use, it will quickly be redownloaded.

`docker login` by default will try and log you into the docker hub, you must create a user first

Once logged in, you can run

`docker push <IMAGE ID>` and `docker pull <IMAGE ID>` to push and pull respectively.

`docker tag <IMAGE ID>` will allow you to change the name of an image or it's repository.

Most of the time, things should follow the following format user/repo:tag, this is actually the format used instead of      \<IMAGE ID> while running docker push and pull. IDs are a unique alternative to using the name.

To find images to pull, run `docker search <name>`

```
root@kube01:~/kubernetes-1.1.7/cluster/images# docker search nginx
NAME                      DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
nginx                     Official build of Nginx.                        2177      [OK]
jwilder/nginx-proxy       Automated Nginx reverse proxy for docker c...   511                  [OK]
richarvey/nginx-php-fpm   Container running Nginx + PHP-FPM capable ...   141                  [OK]
maxexcloo/nginx-php       Docker framework container with Nginx and ...   55                   [OK]
million12/nginx-php       Nginx + PHP-FPM 5.5, 5.6, 7.0 (NG), CentOS...   44                   [OK]
h3nrik/nginx-ldap         NGINX web server with LDAP/AD, SSL and pro...   19                   [OK]
bitnami/nginx             Bitnami nginx Docker Image                      12                   [OK]
webdevops/php-nginx       Nginx with PHP-FPM                              7                    [OK]
maxexcloo/nginx           Docker framework container with Nginx inst...   6                    [OK]
million12/nginx           Nginx: extensible, nicely tuned for better...   4                    [OK]
1science/nginx            Nginx Docker images based on Alpine Linux       2                    [OK]
ixbox/nginx               Nginx on Alpine Linux.                          2                    [OK]
yfix/nginx                Yfix own build of the nginx-extras package      2                    [OK]
boomtownroi/nginx         An nginx container with consul support          1                    [OK]
webdevops/nginx           Nginx container                                 1                    [OK]
dock0/nginx               Arch container running nginx                    1                    [OK]
radial/nginx              Spoke container for Nginx, a high performa...   1                    [OK]
klaemo/nginx              nginx 1.7.0 (mainline)                          1                    [OK]
desertbit/nginx           Deploy Nginx with some useful presets avai...   1                    [OK]
servivum/nginx            Nginx Docker Image with Useful Tools            1                    [OK]
tozd/nginx                Dockerized nginx.                               0                    [OK]
mariorez/nginx            Base Container for Nginx                        0                    [OK]
unblibraries/nginx        Baseline non-PHP nginx container                0                    [OK]
blacklabelops/nginx       Docker Container with Nginx Reverse Proxy ...   0                    [OK]
c4tech/nginx              Several nginx images for web applications.      0                    [OK]
root@kube01:~/kubernetes-1.1.7/cluster/images#
```

So thats how to push and pull images, how do we modify them?

# Modifying docker images

Two ways to make images, usually you'll start from a pre-existing one.

* We can enter the container, make some changes to the filesystem manually, and commit them. 

* we can take an image, supply a docker build file, build the image with the file, and it will automatically make changes to and build the image from the original for us.

### Manual changes

You can enter a running instance with the command `docker attach <IMAGE ID>` or you can start a new one and enter it with `docker exec -i -t <IMAGE ID> /bin/bash`

Once you're done making changes to the filesystem, exit the container with the `exit` command and run `docker commit`

Out of time for now... gotta work on some other stuff.