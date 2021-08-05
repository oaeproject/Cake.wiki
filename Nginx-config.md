This is the nginx config it takes for Cake to work with Hilary: https://gist.github.com/brecke/b287c56072dca7ab8bf8162fa5f2995b

First: start container with `docker run --rm -it -P --network host --name=oae oaeproject/oae-demo:latest`

## Instructions on how to reload nginx using the new cake-ready configuration

### Download the `new` configuration and edit it

```bash
# First, download the template configuration
wget https://gist.githubusercontent.com/brecke/b287c56072dca7ab8bf8162fa5f2995b/raw/6b6999ad008683354cbbc517344ddb197140ec38/nginx.conf -O nginx.new.conf

# Let's edit the IP address
sed -i 's/host.docker.internal/localhost/g' nginx.new.conf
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
wget https://raw.githubusercontent.com/oaeproject/3akai-ux/8eb6012008f684fb80c3f8db24cad8c52d9cc6d7/nginx/nginx.docker.conf -O nginx.old.conf
sed -i 's/host.docker.internal/localhost/g'                       nginx.old.conf
sed -i 's/oae-etherpad/localhost/g'                               nginx.old.conf
sed -i 's/oae-ethercalc/localhost/g'                              nginx.old.conf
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