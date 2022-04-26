Quick introduction to docker, so you don't get lost in our server.

You can find proper documentation [here](https://docs.docker.com/).


## Basic commands
### `docker ps [flags]`
* Shows all currently running containers.
* `-a` flag allows you to print all information about containers, even when they are not running.
* `-aq` as above, but prints only ids.

### `docker run [flags] <image>`
* Allows you to run a container.
* `--name` flag allows you to name a container.
* `-p <host>:<container>` allows you to port forward given host port to the one in the container.
* `-d` runs container in detached mode. <br><br>
Example: `docker run --name website -p 8080:80 -d website`

### `docker logs <container>`
* Prints container's logs.<br><br>
Example: `docker logs 8bea386b3f4c`

### `docker inspect <container>`
* Prints information about a container.<br><br>
Example: `docker inspect website`

### `docker exec [flags] <container> <command>`
* Runs a command in a container.
* `-it <container> /bin/bash` allows you to enter container's shell.