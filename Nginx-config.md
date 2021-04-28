This is the nginx config it takes for Cake to work with Hilary: https://gist.github.com/brecke/b287c56072dca7ab8bf8162fa5f2995b

## Instructions on how to reload nginx using the new cake-ready configuration
```bash
wget https://gist.githubusercontent.com/brecke/b287c56072dca7ab8bf8162fa5f2995b/raw/6b6999ad008683354cbbc517344ddb197140ec38/nginx.conf
# Let's edit the IP address
sed -i 's/192.168.0.148/localhost/g' nginx.conf
# Make sure you're running the OAE demo docker container before running the next command
docker cp ./nginx.conf oae:/home/node/Hilary/3akai-ux/nginx/nginx.conf
docker exec -it oae service nginx restart
```

## Instructions on how to reload nginx using the old configuration

1. Stop container (Ctrl+C works)
2. Start container again: `docker run --rm -it -P --network host --name=oae oaeproject/oae-demo:latest`