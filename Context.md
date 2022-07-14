docker uses contexts to allow you to work on multiple server. https://www.docker.com/blog/how-to-deploy-on-remote-docker-hosts-with-docker-compose/   

- create a context to a remote system.  ```docker context create remote ‐‐docker “host=ssh://user@remotemachine”```
