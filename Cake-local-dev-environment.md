## Initial setup

`Warning: The new OAE frontend is a local development instance. It is not ready for production.`

Before working on the new frontend, you will need a few essentials to get started. 

Bugs and other issues can be reported in our [issue tracker](https://github.com/oaeproject/Cake/issues) and we're always available to help in our [discord channel](https://discord.gg/CcNnbGk).

### Main Requirements

* [Node.js](https://nodejs.org/en/)
* [NPM](https://www.npmjs.com/)
* [Git](https://git-scm.com/)
* [Docker](https://docs.docker.com/engine/installation/)
* [Docker Compose](https://docs.docker.com/engine/reference/commandline/compose/)
* IDE of your choice

***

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

Fork and download the most recent master version of Cake [here](https://github.com/oaeproject/Cake). Then, open the project folder and a terminal (cmd or in your IDE) to do the following:

* Install the dependencies...

```bash
npm install
```

...then start [Rollup](https://rollupjs.org):

```bash
npm run dev
```

This will help you check if the frontend is displaying the project homepage at `http://0.0.0.0:5000/`. At this stage it won't be possible to access other pages since we still haven't made a connection with the backend.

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

## How to reload nginx using the new cake-ready configuration

As soon as the container boots, open a new terminal in your project folder (or one level before, as in the previous image) to download `nginx.new.conf` and `nginx.old.conf` as in the examples below. 

To access the new interface in full, you will first need to create a guest user in the admin area (`admin.oae.com`) with the old oae interface `nginx.old.conf` before reloading the test tenant (`guest.oae.com`) with `nginx.new.conf`. 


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

## How to reload nginx using the old configuration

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

Once these steps are complete, you may go to `admin.oae.com` (admin interface) or `guest.oae.com` (test tenant). 

## Access guest tenant admin area
Congratulations! 

The OAE frontend should be communicating with the backend at this stage. 

The next step is to switch to the old nginx configuration and open `http://admin.oae.com` on your browser. 

![Firefox_Screenshot_2022-02-17T15-54-07 414Z](https://user-images.githubusercontent.com/9168624/154569003-32398af5-fc43-4b46-a461-0a08bd74263f.png)

For testing purposes, use the default combo `administrator` as credentials. During a subsequent production phase, change these to ensure a secure connection. 

### Create/Edit testing guest user

To browse the new frontend and test newsfeed cards, you will need to create a testing guest tenant. Click on the edit icon next to `guest` (under Alias), as shown in the image below.

This is the sequence you need to follow to create a new testing guest user:

![Firefox_Screenshot_2022-02-17T15-54-20 192Z](https://user-images.githubusercontent.com/9168624/154571653-d20db1ce-638c-4836-b70b-6e3e9ef5d581.png)

![Firefox_Screenshot_2022-02-17T15-54-56 610Z](https://user-images.githubusercontent.com/9168624/154571660-cc264faa-48bc-4259-9f01-4144ecfcf34e.png)

![Firefox_Screenshot_2022-02-17T15-55-10 504Z](https://user-images.githubusercontent.com/9168624/154572016-3504d573-4d93-4437-a380-26149178a7d1.png)

![Firefox_Screenshot_2022-02-17T15-55-34 393Z](https://user-images.githubusercontent.com/9168624/154572226-869a5a84-a261-40b7-a445-722d7e244388.png)

![Firefox_Screenshot_2022-02-17T15-55-48 875Z](https://user-images.githubusercontent.com/9168624/154572232-f679ccae-2afd-44c7-871a-b65b11f17ef8.png)

***

On left side menu, go back to `Tenants` and click on the link `guest.oae.com` to go to the old OAE interface. Alternatively, you can type `guest.oae.com` in your browser.

If the following shows, you're going on the right track.

![Firefox_Screenshot_2022-02-17T15-56-08 849Z](https://user-images.githubusercontent.com/9168624/154573179-678a5ac8-ffc9-4fad-a614-23fd005bd5e8.png)

![Firefox_Screenshot_2022-02-17T15-56-16 221Z](https://user-images.githubusercontent.com/9168624/154573195-4e82bbf6-15a4-4c56-8ca7-ce6dcaecc00b.png)

![Firefox_Screenshot_2022-02-17T15-56-28 125Z](https://user-images.githubusercontent.com/9168624/154573212-c854428d-48c6-4ee8-a365-b3aa7759fdb7.png)

Now you can add activities to the news feed to use in the new interface.

### (Optional) Change logo/add auth options

Edit the guest tenant logo by clicking `Skinning` on the left side menu. Careful: the only accepted file extensions are `.png` and `.jpg`.

![Firefox_Screenshot_2022-02-17T21-27-22 667Z](https://user-images.githubusercontent.com/9168624/154574101-b44e35bf-96c5-4a85-9f7d-730318bfd774.png)

To add auth options for development purposes go to `Configuration > OAE Authentication Module`.

![Firefox_Screenshot_2022-02-17T21-28-15 150Z](https://user-images.githubusercontent.com/9168624/154574107-bd23b538-c168-4b78-96f1-c9340b2a2a1c.png)

## Access the new OAE
* Reload nginx to the new configuration..
* .. then start the frontend with `npm run dev` 
* .. and open `http://guest.oae.com`

You should see the homepage:

![Firefox_Screenshot_2022-02-17T15-58-22 777Z](https://user-images.githubusercontent.com/9168624/154575211-dea0194a-decc-4450-bc71-3e9c598345a7.png)

During this stage of development, if you want to navigate to other pages you'll need to add `/{page}` to the link. For example, to open the dashboard, the anchor would be `http://guest.oae.com/dashboard`.

![Firefox_Screenshot_2022-02-17T15-58-44 420Z](https://user-images.githubusercontent.com/9168624/154575225-daf82900-022e-48ef-9dc1-92a3c88d198b.png)

`Note: If you create activities, they will show in the new interface.`