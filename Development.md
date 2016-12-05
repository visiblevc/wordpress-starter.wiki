Build a new version of the Wordpress image:

```
cd php5.6
docker build --no-cache -t visiblevc/wordpress:latest-php5.6 -t visiblevc/wordpress:0.12.0-php5.6 .
cd ../php7.0
docker build --no-cache -t visiblevc/wordpress:latest -t visiblevc/wordpress:latest-php7.0 -t visiblevc/wordpress:0.12.0 -t visiblevc/wordpress:0.12.0-php7.0 .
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