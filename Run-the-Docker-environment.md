# A wordpress development environment

So before we get started with that actual Wordpress workflow, we will first need a development environment. We will use Docker because it is really nice to be able to create whatever development environment you need on your machine without polluting it by installing everything locally. 

That said, this article is not about Docker per say. There are hundreds of resources out there to learn Docker if you want to dive more into it. The rest of the article assumes you have [Docker](https://docs.docker.com/) and [Docker Compose](https://docs.docker.com/compose/install/) installed and we will:

1. Run the Docker WP environment
2. Create your WP theme
3. Interact with the database
4. Install the plugins
5. Setup the uploads/ folder

## 1. Run the Docker WP environment

Let's first grab `visiblevc/wordpress-starter` from [Github](https://github.com/visiblevc/wordpress-starter). Let's very originally name the project... `the-project`:

```
git clone https://github.com/visiblevc/wordpress-starter the-project
cd the-project
```

**Pro tip**: The project uses the Docker `visiblevc/wordpress` which is available publicly on the Docker Hub. If you'd like to modify it, the Dockerfile is available in the github repository, feel free to modify it. 

With Docker and Docker Compose installed and running, simply run:

```
docker-compose up
# visit localhost:8080
```

NOTE for Mac OS: If you are running boot2docker and don't see anything, you might need to forward the ports from VirtualBox to your local machine. To do so, simply run this command `VBoxManage controlvm boot2docker-vm natpf1 "wp,tcp,127.0.0.1,8080,,8080"`.

Voila! you have a fresh install of Wordpress with a clean database. Let's create a new theme.

## 2. Create your WP theme

We will create a theme we will very originally name... `the-theme`. Obviously you can use an existing theme instead. 

So now we have a theme at `/wp-content/themes/my-theme`. But at this point Docker doesn't know about it because we haven't told it where to look for. The `docker-compose.yml` file is where all the orchestration takes place. Put simply, when you run `docker-compose up`, it takes care of running a mysql server and an apache server with PHP and Wordpress installed. And it also is responsible of sharing folders with the host. To make our theme available to our Wordpress install, we can modify the `volumes` section of our `wordpress` container of the `docker-compose.yml` file:

```
wordpress:
  # ...
  volumes:
    - ./data:/data
    - ./wp-content/themes/the-theme:/app/wp-content/themes/the-theme
```

This tells docker to mount your theme `/wp-content/themes/the-theme` at `/app/wp-content/themes/the-theme` on the server. If you are still running the server, you can kill it (`ctrl+c`) and run it again with `docker-compose up` so it takes our new mounting into account. This time, your theme will be shared. It means that you can locally modify the theme and the changes will be picked up by the server running with Docker.

## 3. Interact with the database

When you ran `docker-compose up` the first time, it configured Wordpress for you and created an empty database. It is fine if you want to start from scratch but in our case, we already have a WP website and want to reuse its database.

If there is a `/data/database.sql` file in your project the first time your run `docker-compose up`, it will actually use it to populate the database. It is convenient when you need to setup someone quickly to work on the site.

But there are situations when you want to bring your production database locally or vice versa. There is a great plugin named [WP Migrate DB](https://deliciousbrains.com/wp-migrate-db-pro/) that helps with getting dumps of the database. It is especially useful since it takes care of the search and replace for you. For instance your production server might run at `the-project.com` but the local one is at `localhost:8080`, WP Migrate DB will replace them for you.

You might have noticed we share the `/data/` folder with the Docker container inside the `docker-compose.yml`. So if you have a dump at `/data/database.sql`, you can restore/backup the database with those two commands:

```
# restore the database with /data/database.sql
docker-compose run wordpress /scripts/restore-db.sh

# dump the database to /data/database_bk.sql
docker-compose run wordpress /scripts/backup-db.sh
```

## 4. Install the plugins

You might have noticed that we are not versionning wordpress core file. We won't version control plugins either. The way this project is setup, we only track the files relevant to our specific project, namely our theme.

We don't want to store Wordpress core files or plugins because they are versionned and can be updated. If you do version them, as soon as you have multiple instances of the project (think development and production), you will find yourself having to sync those core files. Imagine one of your wordpress users (non technical) updates Wordpress on your production server, if you were versionning the core files, the repositories would be out of sync... and it sucks! The truth is that 99% of the time, you want the latest version of Wordpress and the plugins.

So how do you get the latest version? It is simple, there is a `/data/plugins` file where you can put the name of the plugins, one by line, that you want in your project. And then you have 2 scripts that will install or remove them for you:

```
# install plugins
docker-compose run wordpress /scripts/restore-db.sh

# remove all plugins
docker-compose run wordpress /scripts/remove-plugins.sh
``` 

So for instance, let's say you want to remove the default plugins and install `wp-migrate-db`, add it to the file `/data/plugins` and run:

```
docker-compose run wordpress /scripts/remove-plugins.sh
docker-compose run wordpress /scripts/install-plugins.sh
```

You will see the plugins files under `/wp-content/plugins` but they are git ignored.

**Pro tip**: In the event you need a specific version of a plugin, or a plugin that is not available to download automatically from Wordpress or that is specific to your project, it is ok to version control it! In that case, you will need to whitelist the specific plugin in your `.gitignore`:

```
!wp-content/plugins/
wp-content/plugins/*
!wp-content/plugins/the-exception-plugin
```

## 5. Setup the uploads/ folder

You don't want to version uploads either because they change in production and syncing the changes with git is a terrible idea. So we are mounting the `/wp-content/uploads` directory from the server and you can drop them in your local project to have access to them but just don't version them!

We will see in another article how we store our assets in S3 and Cloudfront anyway for performance.

## Conclusion

So we now have a working Wordpress install, with a custom theme, a database, and our plugins.

If for some reason you have custom needs (editing the `.htaccess` or `wp-config.php` files for instance), you can create theses files and mount them. You are not limited to what was presented above.

In the next article, we will see how we can setup an asset pipeline to make the theme development a lot more pleasant!