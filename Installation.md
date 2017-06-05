### Native 

To run this program locally, you need Go 1.8 installed. 

```sh
go get github.com/appbaseio/abc
cd $GOPATH/src/github.com/appbaseio/abc
go build ./cmd/abc/...
./abc --help
```

### Docker

```sh
git clone https://github.com/appbaseio/abc
cd abc
docker build -t abc .
docker volume create --name abc
```

Volume is used to store abc config files across containers.
Now `abc` can be ran through Docker like in the following example which starts google login.  

```sh
docker run -i --rm -v abc:/root abc login google
```

Some more examples

```sh
docker run -i --rm -v abc:/root abc user
docker run -i --rm -v abc:/root abc apps
```


