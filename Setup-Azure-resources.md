# Setting up required Azure resources

This section will guide you through setting up the Azure resources needed to run the application in Azure. We will create the necessary Azure resources with a Powershell-script.

Make sure you have [installed the all of the other prerequisites](https://github.com/HenrikWM/NNUG_GAB2018/wiki#before-you-begin) before proceeding.

## Get the Azure Powershell cmdlets

To install the module containing the cmdlets, run the following command in an elevated PowerShell session:

```powershell
# Get the NuGet package provider first
Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force

Install-Module -Name AzureRM
Install-Module -Name Azure
```

If you have these modules installed then you might want to update them:

```powershell
Update-Module -Name AzureRM
Update-Module -Name Azure
```

## Run the Azure deploy-script

At the working copy root you will see a `deploy` folder. This folder contains the files used to create and deploy the Azure resources using **Azure Resource Manager**.

* `deploy.ps1`: the powershell-script used to orchestrate the deploy
* `template.json`: the ARM-template that describe the Azure resources needed
* `parameters.json`: the ARM-template parameters needed by `template.json`

Let's re-use the same Powershell session from before. Clone the repository:

```powershell
git clone https://github.com/HenrikWM/NNUG_GAB2018
```

Navigate to the folder with the ARM-templates and deploy-script:

```powershell
cd deploy
```

Open `parameters.json` in a text-editor and enter your initials in the `value` property of the `your_initials` parameter object.

To allow scripts to run, run the command:

```powershell
Set-ExecutionPolicy RemoteSigned
```

Now let's execute the deploy-script:

```powershell
# Replace values for 'subscriptionId' and 'resourceGroupName' 
# When prompted for 'Deployment name', use: 'ARM-deploy'.
.\deploy.ps1 -subscriptionId <your subscription id> -resourceGroupName nnug-gab2018-<your initials> -resourceGroupLocation "West Europe"
```

The script will run for a few moments...

When complete, open the [Azure portal](https://portal.azure.com) and find the resource group `nnug-gab2018-<your initials>`. Verify that your resources look similar to this:

**Resource group name**: 
`nnug-gab2018-<your initials>`

**Storage account**: 
`nnuggab2018<your initials>`

**Website App service**: 
`nnuggab2018<your initials>web`

**Functions App service**: 
`nnuggab2018<your initials>functions`

**App service plan**: 
`nnug-gab2018-<your initials>`

*Note: When you deploy from Visual Studio later on, select these function and website app services by selecting the **Select existing** radio button in the **Pick a publish target->Azure App Service** window. Creating new resources are not necessary as you've just created them here with the deploy-script*.

If everything looks good, congratulations! You are ready to begin the [assignments](https://github.com/HenrikWM/NNUG_GAB2018/wiki/Assignments).

## Troubleshooting

### Deploy fails with 'Cancelled' status

*After execuing `deploy.ps1` and waiting, I get the error `The resource operation completed with terminal provisioning state 'Canceled'`*

This usually means some component timed-out during an installation of a resource. Try running the same command again and it should complete successfully.


