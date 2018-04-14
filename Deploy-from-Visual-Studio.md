# How to deploy from Visual Studio

This section will guide you through deploying the application from Visual Studio. We assume you have cloned the repository and that you either are using `master` branch or have created your own branch from `master`.

## Prerequisites

Before you begin, make sure you have the latest versions of **Visual Studio** and **Azure Functions and Web Job Tools** by installing updates from the **Notifications** flag in Visual Studio.

## Add required configuration

We use hidden `config` files for Debug and Release configuration, i.e. `HiddenAppSettings.config` and `HiddenAppSettings.Release.config`.

1. Open `src\ImageProcessingPipeline\GAB2018.sln`.
2. Add a new file to the root of `GAB.ImageProcessingPipeline.Web`: `HiddenAppSettings.config` and paste in:

```
<?xml version="1.0"?>
<appSettings>
    <add key="APPINSIGHTS_INSTRUMENTATIONKEY" value="## APPLICATION INSIGHTS INSTRUMENTATION KEY ##"/>
    <add key="BlobStorage" value="## AZURE STORAGE CONNECTION STRING ##" />
    <add key="Endpoints.IngressFunction.BaseUrl" value="## INGRESS FUNCTION URL ##" />
    <add key="FunctionsKey" value="## FUNCTIONS KEY ##" />
</appSettings>
```
3. Repeat step 2 with new file: `HiddenAppSettings.Release.config`.
4. For local development you can leave `APPINSIGHTS_INSTRUMENTATIONKEY` and `FunctionsKey` empty in `HiddenAppSettings.config`, and only use them in `HiddenAppSettings.Release.config`.

### Application Insights

We recommended that you create an **Application Insights** application. It will give you detailed information during troubleshooting later on when your application is deployed. 

1. In the [Azure Portal](https://portal.azure.com), click on **Create a resource** in the left menu. Select  **Application Insights**. 
2. Create with `name`: `nnuggab2018-<your initials>` and existing `resource group`: `nnug-gab2018-<your initials>`. If you haven't created a resource group yet, see the [Setup resources for the example solution](https://github.com/HenrikWM/NNUG_GAB2018/wiki/Setup-the-Azure-resources-for-the-example-solution) guide before proceeding. Leave the rest as default values.
3. Click on **Create**
4. Click on your Application Insights application when it's ready. 
5. Click on the **Overview** menu item on the left-hand side, and find the *Instrumentation Key* setting under **Essentials** and copy the GUID.
5. Paste the GUID into your `APPINSIGHTS_INSTRUMENTATIONKEY` app setting of your `HiddenAppSettings.Release.config`

### Azure Storage

1. In the [Azure Portal](https://portal.azure.com), navigate to your Storage Account `nnuggab2018<your initials>`.
2. Click on `Access Keys` on the left-hand side menu and copy the **Key 1** **Connection String**.
3. Paste the connection string into your `BlobStorage` app setting in both config-files.

### Functions App Service url

1. In the [Azure Portal](https://portal.azure.com), navigate to your Functions App Service `nnuggab2018<your initials>functions`.
2. Find the **URL** setting and copy the URL.
3. Paste the URL into your `Endpoints.IngressFunction.BaseUrl` app setting with a trailing '/' of your `HiddenAppSettings.Release.config`. For your `HiddenAppSettings.config`, use `http://localhost:7071`

### Functions key

The functions are deployed with Function-authorization, meaning we use a custom HTTP-header to send a key for authenticating the requesting client.

1. On the same page as the previous step, click on **Function App Settings**.
2. Under **Host Keys**, copy the `default `key.
3. Paste the key into your `FunctionsKey` app setting of your `HiddenAppSettings.Release.config`
