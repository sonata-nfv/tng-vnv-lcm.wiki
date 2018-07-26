### The LCM has two main responsibilities

- to receive any notification of changes to network service or tests that have been stored in the appropriate repository and translate that change into a corresponding test execution plan
- to execute that plan and to present the results to the requesting entity

![lcm component view](https://raw.githubusercontent.com/wiki/sonata-nfv/tng-vnv-lcm/images/lcm-component.png)



There are two core components in this initial version of the LCM.

- 
  **Scheduler:** Responsible for gathering and creating the list of tests and relevant NS's for execution known as the test execution plan by the workflow component

- **Workflow:** Responsible for the coordination of the execution of the list of tests and NS's created by the Scheduler


The initial release uses the existing Catalogues and Repositories that reside in the target SP (Sonata SP in this case) . Since this creates a dependency on the underlying SP we will consider how best to implement the separation of the V&V catalogs in a future release in order to be able to implement distributed features where the catalogs or repositories cannot be shared.

The basic workflow for this initial release is outlined below

![lcm flow](https://raw.githubusercontent.com/wiki/sonata-nfv/tng-vnv-lcm/images/lcm-flow.png)
