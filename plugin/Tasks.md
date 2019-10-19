Kotless have two types of tasks &mdash; service and end-user. In spite of fact that service
tasks are also available for end-user, you should not call them explicitly. All of them will
be called as dependencies of end-user tasks.

Note, that 99% percent of the time you should execute just `./gradlew deploy`

End-user tasks:
* `deploy` &mdash; task that actually deploy your Kotless-based application to cloud provider.
   Task will call all other needed tasks by dependencies, and most of the time you should use
   only this task.
* `plan` &mdash; task that "plans" the deployment. The result of this task is a log of changes
   that will be applied to cloud provider (Terraform generated)
* `destroy` &mdash; task that "destroys" the deployment. This task destroys all the resources
create by `deploy` task. By default, task is hidden and can be enabled through extensions.

Service tasks:
* `generate` &mdash; task that generates deployment definition (Terraform code) for your application
* `init` &mdash; task that performs `terraform init` on generated Terraform code
* `download_terraform` &mdash; task that downloads required version of Terraform from HashiCorp site

