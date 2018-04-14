# How to deploy the finished example solution

This section will guide you through setting up the Azure resources needed to run the example solution.

## Setup required Azure resources

### Configure Azure powershell

First make sure you have the NuGet provider.

1. Run: `Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force`

Then install the Azure Powershell command line tooling:

2. Run: `Install-Module -Name AzureRM`
3. Run: `Install-Module -Name Azure`

If you already know you have these modules install, you might want to update them:

2. Run: `Update-Module -Name AzureRM`
3. Run: `Update-Module -Name Azure`

### Run deploy-scripts with Powershell

In the `deploy` folder we have 3 files used to automate the deployment of the application using **Azure Resource Management**.

* `deploy.ps1`: the powershell-script used to orchestrate the deploy
* `template.json`: the ARM-template that describe the Azure resources needed
* `parameters.json`: the ARM-template parameters needed by `template.json`

1. Clone this repo using HTTPS or SSH: `git clone <repo url>`
2. Open `parameters.json` and enter your initials where instructed.
3. Open a Powershell-window and navigate to `deploy` in the git checkout directory.
4. To allow scripts to run, run the command: `Set-ExecutionPolicy RemoteSigned`.
5. Now run the deploy-script, run: 

`.\deploy.ps1 -subscriptionId <your subscription id> -resourceGroupName nnug-gab2018-<your initials> -resourceGroupLocation "West Europe"`

When prompted, enter `Deployment name`: `ARM-deploy` and log in with your Azure account.

The script will run for a few moments and when complete all of the resources you need will be ready.

Your resources will look similar to this:

**Resource group name**: `nnug-gab2018-<your initials>`

**Storage account**: `nnuggab2018<your initials>`

**Website App service**: `nnuggab2018<your initials>web`

**Functions App service**: `nnuggab2018<your initials>functions`

**App service plan**: `nnug-gab2018-<your initials>`

*Note: When you deploy from Visual Studio later on, select these function and website app services by selecting the **Select existing** radio button in the **Pick a publish target->Azure App Service** window. Creating new resources are not neccessary as you've just created them with the deploy-script*.

Continue to [configure and deploy from Visual Studio](ef) to deploy the application

