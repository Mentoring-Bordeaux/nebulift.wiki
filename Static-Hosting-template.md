# Static Hosting template

## What it does

This template creates an Azure Storage Account to host an `index.html` file.

The URL is given after running `pulumi up`.

## Installation instructions 

Firstly, go in the template folder.

Log in to Azure and Pulumi :

```bash
az login 
pulumi login
pulumi stack select
```

> [!IMPORTANT]  
> If `pulumi stack select` asks to create a new stack, write `<YOUR-PULUMI-USERNAME>/dev`.
>
> Your Pulumi username can be found using `pulumi login`.

Then, you need to [create a GitHub access token](https://github.com/settings/tokens/new).
Make sure to check `repo` and `delete_repo` for Pulumi to be able to create and remove repositories from your GitHub account.

Run the following command to generate Pulumi.dev.yaml :
```
pulumi config set github:token <YOUR-GITHUB-TOKEN> --secret
```

Then, to run the Pulumi code, use :

```bash
pulumi up
```
