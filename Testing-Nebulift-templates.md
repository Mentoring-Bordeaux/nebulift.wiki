# Basis of Pulumi testing

https://www.pulumi.com/docs/iac/concepts/testing/

Pulumi abstracts the entirety of infrastructure testing workflow with its SDKs, with 3 levels of testing :

### Unit testing 

Evaluates the code in isolation with **mocks** returning dummy data. Cloud resources are **not** created.
* Very fast (ms)
* Same language as code
* Deterministic, white-box or black-box (at choice)
* Targets resource inputs

### Property testing

Pulumi offers guardrails to enforce compliance for cloud resources : Policy as Code, or "CrossGuard". Property testing leverages policy definition to create invariants, or properties, that must hold for a specific stack they are working on. Property tests can evaluate real values returned from the cloud provider instead of the mocked ones.
* Fast (s)
* Node.js (TS allowed) or Python
* Provider-dependent, white-box
* Targets resource inputs and outputs

### Integration testing

Deploy cloud resources and validate their actual behavior in an ephemeral environment with Pulumi CLI. When the resources are deployed, the test retrieves endpoints of the infrastructure from the stack outputs: usually, a URL or a public IP address. When the tests finish, the infrastructure is destroyed.
* Slow (min)
* Any Pulumi language
* Resource-dependent, black-box
* Targets built resources as external endpoints

# Template test architecture



# Best practices

# What to do if a template fails to pass its tests ?