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
for add new service move to project
```bash
 $ cd UberCoolAPI
 UberCoolAPI/$ mmo add service auth
```
## start development mode (rebuild and restart on save)
when you add some plugins to mmo.yaml, you can run it by
```bash
 UberCoolAPI/$ mmo gen
```