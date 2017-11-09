Welcome to the deckschrubber wiki!

## How to Dockerize?

In order to have a minimum image footprint(~7+MB), the dockerize process had avoid to use the offical [golang image](https://hub.docker.com/_/golang/).
But to compile golang app alone and build the image from a minimum image that only contains a standard CA certificate [centurylink/ca-certs](https://hub.docker.com/r/centurylink/ca-certs/).
Please follow these steps to have a working image built and pushed:


* **Compile golang app with the following command**

```
CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .
```

* **Build and push the image with proper tag**

```
docker build -t your.registry.com:5000/someproject/deckschrubber:20171025-3-SNAPSHOT .
docker push your.registry.com:5000/someproject/deckschrubber:20171025-3-SNAPSHOT 
```

* **Run deckschrubber as image**

```
docker run --rm --name registry-retention-runner  your.registry.com:5000/someproject/deckschrubber -registry http://your.registry.com:5000 -repos developer/myapp,developer/deckschrubber -username someone -password urpwd -insecure
