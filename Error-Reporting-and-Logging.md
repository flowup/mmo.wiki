The following sections describe the logging and error standard and provide an overview of the this process.

## Logging level

It is recommended to use the logging standard in following levels:
1. **DEBUG** - provides debugging messages to us, if it is turn on.
2. **INFO** - Anything that we want to know, when a scheduled job started/ended. 
3. **WARN** - Any message that might warn us of potential problems.
4. **ERROR** - Any error/exception that is or might be critical.

## Using Logrus
Logrus is a structured **logger** for Go. Package `github.com/sirupsen/logrus`.
Example of logging level standard:
```go
log.Debugln("Running service " + service)
log.Infof("Project %s was created", arg)
log.Warnln("Initializing mmo in an existing folder. Do you want to proceed? [y/n]: ")
log.Error(err)
```
Logrus also offers many features like a `log.WithFields` where we can define helper properties, which give us better overview above function. Example of using this feature:
```go
func debug(c *cli.Context, message string) {
	if c.GlobalBool("debug") {
		log.SetLevel(log.DebugLevel)
	}

	log.WithFields(log.Fields{
		"arg":     c.Args(),
		"flags":   c.GlobalFlagNames(),
		"command": c.Command.Name,
	}).Debugln(message)
}
```
Important parameters to be logged include:
* input arguments
* flags
* commands
