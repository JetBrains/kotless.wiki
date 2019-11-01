Ktor DSL supports local run of application.

It means that application may be ran via `local` task in Gradle. It
will use Netty Ktor engine and start by default on port `8080`.

You may set configuration of local run in a configuration of plugin
extensions:

```kotlin
extensions {
    local {
        //change default local port
        port = 9090
    }   
}
```
 
Note, that local run will not spin up any AWS replacement
environment. So, in case your application uses other than ApiGateway 
AWS services  &mdash; you will still need to deploy it to AWS to run.
