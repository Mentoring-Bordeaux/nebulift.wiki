This page details Nebulift infrastructure on Azure and how to deploy it using Pulumi.

# Content of Nebulift infrastructure

* **Resource group**
* **Web Application** hosting the back-end .NET API
* **Static Web App** hosting the front-end Nuxt web page

# Deploy Nebulift infrastructure

Go to the nebulift infra folder and install corresponding .NET Pulumi project

`cd infra
dotnet restore`

Upload the infra using Pulumi CLI 

`pulumi up`

Choose the corresponding stack (i.e. environment : dev, prod, test...). 
Pulumi will automatically _diff_ the already existing resources and the new resources to be added, confirm or not the infrastructure installation.