## prerequisites
- Go 1.9 [golang.org](https://golang.org/dl/)
- Docker [docker.com](https://docs.docker.com/engine/installation/)

## installation
```bash
 $ go get -u github.com/flowup/mmo
```
## creating new project
```bash
 $ mmo init UberCoolAPI
```
## creating services
```bash
 $ cd UberCoolAPI
 UberCoolAPI/$ mmo add service auth
```
## start development mode (rebuild and restart on save)
```bash
 UberCoolAPI/$ mmo gen
```