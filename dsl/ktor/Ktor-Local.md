Ktor DSL supports the local run of the application.

It means that the application may be run via a `local` task in Gradle.
It will use Netty Ktor engine and start on port `8080` by default.

You may set the configuration of local run in a configuration of plugin
extensions:

```kotlin
extensions {
    local {
        //change default local port
        port = 9090
    }   
}
```
 
Note that local run will not spin up any AWS replacement
environment. So, in case your application uses any AWS services 
other than ApiGateway  &mdash; you will still need to deploy it to AWS to run.
