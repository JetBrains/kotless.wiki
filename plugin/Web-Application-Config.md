Web Application configuration in a Kotless gradle plugin defines project-specific 
deployment configuration.


In Web Application configuration you must set `packages` variable &mdash; it is a set
of packages under which Kotless will look for usages of DSL. All other
usages will be ignored.

You may set `route53` variable &mdash; it defines a Route53 alias for your
application. You will need an ACM certificate in us-east-1 to create it.

It is possible to configure lambda parameters &mdash; you should use `lambda`
function for it. You can set a timeout of lambda, memory in MB, and autowarm
configuration.

Here is a simple snippet of the Web Application configuration:

```kotlin
webapp {
    packages = setOf("org.example.kotless")
    route53 = Route53("kotless", "example.com")
    lambda {
        timeoutSec = 300
        memoryMb = 512
    }
}
```
