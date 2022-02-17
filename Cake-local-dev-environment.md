## Initial setup

`Warning: The new OAE frontend is a local development instance. It is not ready for production.`

Before working on the new frontend, you will need a few essentials to get started. 

Bugs and other issues can be reported in our [issue tracker](https://github.com/oaeproject/Cake/issues) and we're always available to help in our [discord channel](https://discord.gg/CcNnbGk).

### Choose an IDE

If you're using [Visual Studio Code](https://code.visualstudio.com/) we recommend installing the official extension [Svelte for VS Code](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode) along with several others:

- [ESlint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [i18n Ally](https://marketplace.visualstudio.com/items?itemName=lokalise.i18n-ally)
- [Babel](https://marketplace.visualstudio.com/items?itemName=mgmcdermott.vscode-language-babel)
- [Svelte intellisense](https://marketplace.visualstudio.com/items?itemName=ardenivanov.svelte-intellisense)
- [Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome) or [Debugger for Firefox](https://marketplace.visualstudio.com/items?itemName=firefox-devtools.vscode-firefox-debug)
- [Stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint)

(The official [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) extension is included in [Svelte for VS Code](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode))

### Download the latest version of Cake
* Install the dependencies...

```bash
npm install
```

...then start [Rollup](https://rollupjs.org):

```bash
npm run dev
```

This will help you check if the frontend is displaying the project homepage. At this stage it won't be possible to access other pages since we haven't made a connection with the backend.

###  Setup Docker
The recommended way to install docker is to follow the official guide at https://docs.docker.com/engine/installation/. Make sure you have `docker` version `>= 17.x` and `docker-compose` version `>= 1.6.0` before you proceed to cloning the repos. Check your versions by running the following commands:

```
$ docker -v
Docker version 17.03.0-ce, build 60ccb2265
$ docker-compose -v
docker-compose version 1.11.2, build dfed245
```

Also, don't forget the [post-install instructions](https://docs.docker.com/engine/installation/linux/linux-postinstall/) if you're using linux.


## Get started
This is the nginx config it takes for Cake to work with Hilary: https://gist.github.com/brecke/b287c56072dca7ab8bf8162fa5f2995b 

Place the file `nginx.conf` inside a folder with Cake to access it quickly. The final result should look like this:

![Screenshot_from_2021-11-17_09-05-47](https://user-images.githubusercontent.com/9168624/154390218-8050e2e6-776f-4cd7-bfc8-8d86436e014f.png)


### Setup DNS entries (for Linux only)

You'll still need to [set up the dns entries](https://hub.docker.com/r/oaeproject/oae-demo), as follows:

```bash
# As root or with sudo
echo "127.0.0.1 admin.oae.com" > /etc/hosts
echo "127.0.0.1 guest.oae.com" > /etc/hosts
```

### Run docker

First: start container with `docker run --rm -it -P --network host --name=oae ghcr.io/oaeproject/oae-demo:master`

## Instructions on how to reload nginx using the new cake-ready configuration

As soon as the container boots, you may go to admin.oae.com (admin interface) or guest.oae.com (test tenant).

For now, open a new window 

### Download the `new` configuration and edit it

```bash
# First, download the template configuration
wget https://gist.githubusercontent.com/brecke/b287c56072dca7ab8bf8162fa5f2995b/raw/be87e6d44df1f407f0f108362028e3d4e276ca42/nginx.conf -O nginx.new.conf

# Let's edit the IP address
sed -i 's/host.docker.internal/localhost/g'                       nginx.new.conf
sed -i 's/\/usr\/src\//\/home\/node\//g'                          nginx.new.conf
sed -i 's/\/usr\/share\/files/\/home\/node\/Hilary\/tmp\/files/g' nginx.new.conf
```

### Copy to container and reload

```bash
#
# Make sure you're running the OAE demo docker container before running the next command
#
# 1 Copy the config file into the docker container
docker cp nginx.new.conf oae:/etc/nginx/nginx.conf
# 2 Reload the nginx service
docker exec -it oae service nginx restart
```

## Instructions on how to reload nginx using the old configuration

### Download the `old` configuration and edit it

```bash
wget https://raw.githubusercontent.com/oaeproject/3akai-ux/master/nginx/nginx.docker.conf -O nginx.old.conf
sed -i 's/host.docker.internal/localhost/g'                       nginx.old.conf
sed -i 's/\/usr\/src\//\/home\/node\//g'                          nginx.old.conf
sed -i 's/\/usr\/share\/files/\/home\/node\/Hilary\/tmp\/files/g' nginx.old.conf
```

### Copy to container and reload

```bash
# 1 Copy the config file into the docker container
docker cp nginx.old.conf oae:/etc/nginx/nginx.conf
# 2 Reload the nginx service
docker exec -it oae service nginx restart
```
## Access guest tenant admin area
Congratulations! 

The OAE frontend should be communicating with the backend at this stage. 

The next step is to switch to the old nginx configuration and open `http://admin.oae.com` on your browser. 

![Firefox_Screenshot_2022-02-17T15-54-07 414Z](https://user-images.githubusercontent.com/9168624/154522250-d2193c16-b510-4fdc-a3eb-afdb055de57a.png)

For testing purposes, use the user/password combo `administrator`.

### Create/Edit testing guest user

Create a new testing guest tenant (as shown in the image below) to browse the new frontend.

(image)

Click on the link and go to the old OAE interface. If the following shows, you're going on the right track.

(image)

### (Optional) Change logo/add auth options

Edit the guest tenant logo (only accepts `.png` and `.jpg` file extensions).

(image)

Add auth options for development purposes.

(image)


## Access the new OAE
* Reload nginx to the new configuration..
* .. then start the frontend with `npm run` 
* .. and open `http://guest.oae.com`

During this stage of development, if you want to navigate to other pages you'll need to add `/{page}` to the link. For example, to open the dashboard, the anchor would be `http://guest.oae.com/dashboard`.
