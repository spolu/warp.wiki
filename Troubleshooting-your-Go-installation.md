- [Does `go version` return something?](#does-go-version-return-something)
- [Does `echo $GOPATH` return something?](#does-echo-gopath-return-something)

## Does `go version` return something?

If not, please install Go.

#### Installing Go

Follow the instructions from [Go's Getting Started](https://golang.org/doc/install). If your version is below `1.7.x`, you should consider upgrading Go. 

#### Upgrading Go

Go generally installs itself under one directory generally stored in the environment variable `$GOROOT`. To upgrade Go, you want to delete your `$GOROOT` (generally `/usr/local/go`). You can find your `$GOROOT` (if not set as an environment variable) by running `which go` (generally returns `/usr/local/go/bin/go`, meaning here that your `$GOROOT` is `/usr/local/go` as expected). To delete your `$GOROOT` you'll want to run the following command as *root* or using `sudo`:
```
# Nothing other than the Go distribution is generally stored under `$GOROOT`, so it's safe to delete, but you should consider saving it beforehand if you have a doubt.
rm -rf /usr/local/go
```

You can then follow the installation instructions above.

## Does `echo $GOPATH` return something?

