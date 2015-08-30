Build a new version of the Wordpress image:

```
ID=$(docker build -t visiblevc/wordpress .)
docker tag $ID visiblevc/wordpress:0.1.0
docker tag -f $ID visiblevc/wordpress:latest
```

Deploy it to Docker Hub:

```
docker push visiblevc/wordpress
```

Clear local image:

```
docker images
docker rmi -f visiblevc/wordpress
docker pull visiblevc/wordpress
```