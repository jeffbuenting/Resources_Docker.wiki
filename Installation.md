# Remote Server

- create a docker group (probably already exists) and add users to it so they will be able to access the docker socket without being root.
https://docs.docker.com/engine/install/linux-postinstall/

# Client

```
choco install docker-compose docker-cli
```

Note: you need to enable ssh key authentication to use these commands on a remote server: https://github.com/jeffbuenting/Resources_RHEL/wiki/SSH

