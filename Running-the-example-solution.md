# How to deploy and run the example

This section will guide you through setting up the Azure resources needed to run the example solution.

## Setup required Azure resources

In the `deploy` folder we have 3 files used to automate the deployment of the application using **Azure Resource Management**.

* `deploy.ps1`: the powershell-script used to orchestrate the deploy
* `template.json`: the ARM-template that describe the Azure resources needed
* `parameters.json`: the ARM-template parameters needed by `template.json`

1. Clone this repo using HTTPS or SSH: `git clone <repo url>`
2. Open `parameters.json` and enter your initials where instructed.
2. Open a Powershell-window and navigate to `deploy` in the git checkout directory.
3. Run: `Set-ExecutionPolicy RemoteSigned` to allow script to run.
4. Run: `.\deploy.ps1 -subscriptionId 021b8c4c-f06e-465d-823d-cd68da944c0e -resourceGroupName nnug-gab2018-xxx -resourceGroupLocation "West Europe"`

The script will run, and after a few moments all of the resources you need will be ready.

## Build the code and deploy your application

