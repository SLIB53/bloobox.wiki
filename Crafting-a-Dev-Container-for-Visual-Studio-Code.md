This guide demonstrates how to create a simple development container and a persistent "workspace" volume using `docker`. See the [Development Container Specification](https://containers.dev) for a more advanced alternative.

**Outcomes:**

1. A Docker volume is created for persisting a `workspace` directory.
2. A persistent Docker container is created, with the volume mounted to the `workspace` directory.
3. A user shell process inside the Docker container is attached to a terminal.
4. Additional development tools are installed.

**Estimated time to complete:** _5-10 minutes_

## Step 1: Create the Docker Volume

Use `docker volume` to create a Docker volume:

```sh
docker volume create devbox-example-workspace
```

## Step 2: Create the Docker Container

Use `docker run` to create a Fedora container:

The following command will create a Fedora container that will stay alive by using the `sleep infinity` as the root process. The `--volume` option is used to mount the `devbox-example-workspace` volume to the `/workspace` directory. The `--detach` option is used to run the container in the background.


```sh
docker run \
 --detach \
 --mount source=devbox-example-workspace,target=/root/workspace \
 --name devbox-example \
 ghcr.io/slib53/bloobox sleep infinity
```

## Step 3: Attach to the Container

You can now use the [Remote Development Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) to attach to the container (look for the `Dev Containers: Attach to Running Container...` from the command palette [Shift+⌘+P]). After attaching, VS Code will install a developement server inside the container.

VS Code will allow you to run commands inside the container using the integrated terminal. You can also use the `docker exec` command to run commands inside the container.

### Alternative: Attach to the Container Manually

Use `docker exec` on the host to attach to the container:

```sh
docker exec --interactive --tty devbox-example bash
```

You can exit the shell at any time, which will only end the `bash` shell process, but not the container. In other words, the container will continue to run in the background via the original `sleep infinity` process.

## Step 4: Install Development Tools

Additional development tools can be installed using `dnf`. Bloobox provides installation scripts for AWS, Terraform, and other tools.

For example, install extras using the install extras script:

```sh
fish ~/scripts/install_extras.fish
```

See the [README](https://github.com/SLIB53/bloobox#installers) for more info.

## Further Steps

### Recreating the Container

Since the workspace volume is still available, you can re-create the container and attach to it again.

First, remove the container:

```sh
docker container rm `docker container stop devbox-example`
```

Create the container using the same command as in Step 2.

**Note:** If you are interested in "snapshotting" the container, you can use `docker commit` to create a new image from the container.
