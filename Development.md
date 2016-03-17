Build a new version of the Wordpress image:

```
docker build --no-cache -t visiblevc/wordpress .
docker tag visiblevc/wordpress visiblevc/wordpress:0.1.0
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