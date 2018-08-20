You can use Docker to run the wiki!

If you do not want to use the default library folder, create a `.env` file and set `HOST_LIBRARY` to the folder you have your markdown files o your own computer.

```bash
cp .env.dist .env
vi .env
# Change the `HOST_LIBRARY=/path/to/markdown/files`
HOST_LIBRARY=/path/to/markdown/files
```

Remember to keep the the LIBRARY line on your `config.php` file commented.

```php
// define('LIBRARY', '/path/to/wiki/library');
```

Build the images and run the container.

```bash
docker build -t wikitten .
docker run -it --name wikitten -v `pwd`:/var/www -p 9000:9000 wikitten
```

This will build the Docker container using the Dockerfile in this repository and then run the container mounting the current directory as the web root and exposing port 9000 from inside the container back to your machine.

This will enable you to go to [http://localhost:9000](http://localhost:9000) and view the wiki.

Also there is a docker-composer file provided.

This will stop you having to run the above commands and just run a single one:
```bash
docker-compose up
```

#### You will have to have Docker and docker-compose installed ####