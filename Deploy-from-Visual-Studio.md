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
### AppSettings

#### Application Insights

We recommended that you create an **Application Insights** application. It will give you detailed information during troubleshooting later on.

1. Go to the [Azure Portal](https://portal.azure.com) and click on **Create a resource** in the left menu. Select  **Application Insights**. 
2. Create with `name`: `nnuggab2018-<your initials>` and existing `resource group`: `nnug-gab2018-<your initials>`. If you haven't created a resource group yet, see the [er](er) before proceeding. Leave the rest as default values.
3. Click on **Create**
4. 



