This quickstart covers basic usage of **mmo** from project creation to its continuous development. All services will be generated in Golang for the sake of simplicity (as Go is default language).

## Prerequisites
- [Go >= 1.9](https://golang.org/dl/)
- [Docker](https://docs.docker.com/engine/installation/)

## Installation
Installing the latest version of **mmo** can be done using `go get`. If your project depends on older version, you can always download them from [releases](https://github.com/flowup/mmo/releases).

```bash
 $ go get -u github.com/flowup/mmo
```

## Creating new project
**mmo** automaticaly creates a folder with all root contents for you. This will initialize project with zero initial services.

```bash
 $ mmo init myapp
```
## Creating the first service

```bash
 $ cd myapp
 $ mmo add service auth
```
## Regenerating APIs
when you add some plugins to mmo.yaml, you can run it by
```bash
 $ mmo gen
```