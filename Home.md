# Welcome to the autoconfigure-proxy wiki!

## Use 
For how to use the CLI [Use](Use.md)

## About 
For a crash course in proxies and why you can't reach the internet at work see [Proxy CrashCourse](ProxyCrashCourse.md)

Or for a list of commands see [Proxy Commands](ProxyCommands.md)

## Contributing 

### Prerequisites 

This was built with 
* java (JDK 1.8)
* Maven

If you're trying to download the maven repositories you might need this command to get around the proxy 
```sh
 mvn install -DproxySet=true -DproxyHost=<PROXY_HOST> -DproxyPort=<PROXY_PORT>
```
