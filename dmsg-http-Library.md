# Overview

The dmsg via http package is a golang utility library. It aims to simplify the process of using dmsg via http (e.g in CX apps) by providing an easy-to-use package.

The library is based on the already existing http library and holds a wrapping struct which implements the http interface (could potentially be limited to a subset of it). It also contains a wrapper for the config used in the requests and implements a new request function without type, and only the destination pub key and body. All relevant information is therefore sent through the body.

Config parameters are similar to the ones which already exist in the http library (e.g timeouts). An example request would look like this:

```
dmsg-http.Client{pubKey: "23324234", timeout: "30s"}
client.Request(<request body goes here>)
```

We will also provide at least one working example of a webserver/client communicating successful via this library.