Domain Specific Languages used by Kotless provide a way of defining serverless applications. 

Right now, there are two DSLs supported:
* **Planned for 0.1.2 version:** Ktor DSL &mdash; Ktor engine that is introspected by Kotless. You are using standard Ktor syntax and Kotless generates deployment for it.
* Kotless DSL &mdash; Kotless own DSL that provides annotations to declare routing, scheduled events, etc.

We propose to use Ktor DSL in case you are already familiar with this framework or get used to function-based declaration of routing. In case you like annotation APIs more &mdash; use Kotless DSL.
