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

Our Nebulift templates being minimal code with precise granularity, a guideline for template testing must be held.

Unit tests of a template are **mandatory** : each template must have his test sibling that can validate its behavior at will. But they do not suffice to guarantee quality.

Property tests have a **defined scope** : policy templates will be mainly tested through this kind of test. Other kind of resources may or may not need property tests : if a resource is "policy-less" (it does not hold any meaningful configuration for it to work), property tests are not useful, however for "policy-ful" resources, the need for property tests is to be considered.
Policy tests can also act as transversal tests to verify global properties on a cloud provider, or on multiple templates at once.

Integration tests are **mandatory**, as they are the only way to test an infrastructure in a real environment ; but, as they are slow and costly, they need to be organized : it is advised to test templates in a "bulky" way (multiple resources at once), as interaction in the system need to be validated as well. They may not be launched on each commit, but rather scheduled in time, with attention kept on cost, to not spend too much time or money on those tests.

### Beyond integration testing

Any "cloud testing" beyond integration, aimed at validating production infrastructure, is to be addressed. Those tests are out of Pulumi's scope, and are very probably responsibility of the user and not Nebulift. A question arises : do we then provide users with a way to "cloud test" their projects ?

# Best practices

Pulumi tests can be rather difficult to write, and necessitate a skill upgrading. But most importantly, they can be difficult to **design** : the designer of each template needs to define a precise contract for its specifications as a base for testing.

For efficiency measure, we strongly advise to develop each template in pairs, with a TDD approach, either : 
- One designs and tests, the other implements
- One designs and implements, the other tests

# What to do if a template fails to pass its tests ?

We need to monitor "template health" : map tests for each template, their nature, their gravity, and if the template passes them or not.

Bases on these factors, we can decide whether we keep those templates uploaded or not, if we indicate to the user the issues associates, etc.