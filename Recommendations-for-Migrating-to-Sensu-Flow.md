## Intended Audience
Your are Sensu user who has been using a configuration management system such as puppet to manage both the Sensu service provisioning as well as the Sensu monitoring workloads, but you want to transition to using a GitOps approach for the Sensu monitoring workloads across several namespaces so that you can better separate the concerns of the team responsible for making sure Sensu is available as a service, and the teams that need to use Sensu to develop and maintain their own monitoring workloads in a self-service capacity.

## Starting point assumptions
1. There is an operational supported Sensu service up and running with monitoring workloads.
2. There is a new Sensu service with administrative user and storage configured with no monitoring workloads.

