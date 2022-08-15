## DRAFT
## Intended Audience
Your are Sensu user who has been using a configuration management system such as puppet to manage both the Sensu service provisioning as well as the Sensu monitoring workloads, but you want to transition to using a GitOps approach for the Sensu monitoring workloads across several namespaces so that you can better separate the concerns of the team responsible for making sure Sensu is available as a service, and the teams that need to use Sensu to develop and maintain their own monitoring workloads in a self-service capacity.

## Goal
Migrate the monitoring workloads in a Sensu namespace to sensu-flow.  For the purpose of this discussion all cluster-wide Sensu resources are out of scope. Cluster-wide resources require additional consideration.


## Starting point
* There is an operational supported Sensu service up and running with monitoring workloads.
* There is a new Sensu service with administrative user and storage configured with no monitoring workloads.  

## Step-by-Step Recommendation
### Make sure target namespace exists in new Sensu service

### Setup dedicated user for sensu-flow for target namespace in new Sensu service
1. Create new user

2. Generate API key for dedicated user

3. Create RBAC Role and Role Bindings for dedicated user in target namespace. The follow example provides RBAC read/write access to all Sensu resources in a namespace needed for monitoring workload development. 

Note: Role and Role-bindings are explicitly excluded in this example, to prevent the sensu-flow user from disrupting its own access to the namespace.

### Prepare GitHub repository for namespaced Sensu resources
1. Create repository with the following skeleton directory structure.
2. Configure Sensu-flow GitHub action with using Sensu API key. Note: If you are not using GitHub repository, you can make use of the underlying sensu-flow script that powers the GitHub Actions using the appropriate env_vars for configuration as commented in the script.   

### Migrating Resources
1. use sensuctl dump to create yaml files for each of the following resources and save the results into the GitHub repository following this pattern:

2. Ensure all resources are appropriately labeled so that sensu-flow will recognize the resources

3. Push the commit into the upstream default branch hosted at GitHub and the sensu-flow action should fire. The sensu-flow action will lint your commit and will return an error if your missing a needed label and a few other error conditions. 


## Refactor the repository contents.
### Workflows versus Resources Types.
You might find it easier to manage the contents as named workloads instead of as a collection of resources types.  Sensu-flow supports both patterns. In fact the directory structure under the namespace directory is entirely up to you.  Here's a pattern we recommend for human readability:

If you find that you have a common element used in multiple workflows, then its perfectly find to keep that one resource as a single copy under the common-resources directory if that helps you better manage the collection of resources.


### Optimizing the GitHub actions
You may want to configure a separate GitHub action to validate the repository contents as part of a set of PR tests. There's a pattern for that too.