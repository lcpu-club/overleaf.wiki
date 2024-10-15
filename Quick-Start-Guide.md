## Introduction

Overleaf is deployed via [Docker](https://www.docker.com). Before we start, please install Docker following [this documentation](https://docs.docker.com/engine/install/). **Podman is not supported and tested.**

> Due to the internal complexity, it *can* be arduous and complicated to spin up all services without docker, but Overleaf *does* provide a simple init system. Should you be interested, check out [these codes](https://github.com/lcpu-club/overleaf/tree/main/server-ce/runit) to get some inspiration.

Overleaf provides two images, [`ghcr.io/lcpu-club/sharelatex-base`](https://github.com/lcpu-club/overleaf/pkgs/container/sharelatex-base) and [`ghcr.io/lcpu-club/sharelatex`](https://github.com/lcpu-club/overleaf/pkgs/container/sharelatex). `sharelatex-base` contains all texlive binaries and packages (`tlmgr install scheme-full`) and is used for sandboxed compilation. We provide latest(2024), 2022, 2020 versions of texlive and the image is tagged with {year}.{rev} (rev is a number signifying revision number), e.g. `ghcr.io/lcpu-club/sharelatex-base:2024.1`. `sharelatex` contains the application code and is tagged with standard semantic versioning. 


## Pull all necessary images
```bash
$ docker pull ghcr.io/lcpu-club/sharelatex:latest
$ docker pull ghcr.io/lcpu-club/sharelatex:latest
$ docker pull ghcr.io/lcpu-club/sharelatex:latest
```

If you are using Overleaf Server Pro the image name will be [slightly different](https://github.com/overleaf/overleaf/wiki/Server-Pro:-setup).

### Using a compose file

It is recommended to use our [docker-compose.yml](https://github.com/overleaf/overleaf/blob/master/docker-compose.yml) file to get up and running. In addition to installing and starting Overleaf it also setup [redis](https://redis.io/) and [mongodb](https://www.mongodb.com/), with an option of HTTPS via [nginx proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/). The docker compose file also allows for a nice interface for passing environment variables to Overleaf.

### Operating systems
We recommend a debian based operating system such as Ubuntu for Overleaf, this is what the software has been developed using and most people use when running Overleaf.

### Storing Data & Backups

The directory you mount at `/var/lib/sharelatex` is where Overleaf will store data such as images, this is what you will need to backup, in addition to mongodb & redis. The example mounts it from  `~/sharelatex_data`t but it can be anywhere accessible from the docker image. 

### LaTeX environment

> **Server Pro customers: We strongly recommend using [Sandbox Compiles](https://github.com/sharelatex/sharelatex/wiki/Server-Pro:-sandboxed-compiles) instead of running a custom TeXLive full installation.**
>
> Sandboxed compiles run in the same TeXLive-full environment that is used for LaTeX compiles on Overleaf.com.


To save bandwidth, the Overleaf image only comes with a minimal install of [TeXLive](https://www.tug.org/texlive/). To upgrade to a complete TeXLive installation, run the installation script in the Overleaf container with the following command:

```bash
$ docker exec sharelatex tlmgr install scheme-full
```



Alternatively you can install packages manually as you need by replacing `scheme-full` with the package name.

**Important**: From `3.3.0` release onwards running `tlmgr path add` is required again after every use of `tlmgr install`, in order to correctly symlink all the binaries into the system path.

Note that these changes made inside the `sharelatex` container with `docker exec` are ephemeral --- they will be lost if Compose recreates the container. To make them persistent, you can use `docker commit`:
```
docker commit sharelatex sharelatex/sharelatex:with-texlive-full
```

- docker-compose.yml setups


  Then edit your `docker-compose.yml` to use that image:
  ```yml
  # ...
  services:
      sharelatex:
          image: sharelatex/sharelatex:with-texlive-full
  # ...
  ```

- Toolkit setups

  Add `-with-texlive-full` to the end of your version in `config/version` and run "bin/up -d" again.

  ```
  $ cat config/version
  4.0.5-with-texlive-full
  ```

Note that you will need to remove this committed container and repeat these steps when you [upgrade](https://github.com/overleaf/overleaf/wiki/Upgrading-Containers).

### Creating and Managing users

Once the Overleaf instance is running, visit the `/launchpad` page to set up your first admin user. 

Altenatively, use the following command to create your first user and make them an admin:

```
$ docker exec sharelatex /bin/bash -c "cd /var/www/sharelatex; grunt user:create-admin --email=joe@example.com"
```

This will create a user with the given email address if they don't already exist, and make them an admin user. You will be given a URL to visit where you can set the password for this user and log in for the first time.

**NOTE**: the command above will always yield a URL pointing to `http://localhost/` if you've updated your port forwarding to something like `ports: - 8080:80`, you should use the correct port to visit the password confirmation page: `http://localhost:8080/user/password/set?passwordResetToken=<token>`. Another option is to set `SHARELATEX_SITE_URL` environment variable to `http://localhost:8080` or `http://sharelatex.mydomain.com`.

**Creating normal users**

Once you are logged in as an admin user, you can visit `/admin/register` on your Overleaf instance and create new users. If you have an [email backend configured](https://github.com/overleaf/overleaf/wiki/Configuring-SMTP-Email) the new users will be sent an email with a URL to set their password. If not, you will have to distribute the password reset URLs manually. These are shown when you create a user.

### Support

Our [Support Policy](https://www.overleaf.com/learn/how-to/User_Support_Policy#Server_Pro_.26_Community_Edition) explains how we support Overleaf Server Pro.

Server Pro administrators can contact us at `support@overleaf.com`.


