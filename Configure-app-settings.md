# Configuring required app settings

This section will guide you through setting up the applications with required configuration in order to run locally and when deployed in Azure.

Open the solution file `src\ImageProcessingPipeline\GAB2018.sln` to get started.

## Add app settings for GAB.ImageProcessingPipeline.Web

For this ASP.NET MVC web app we use `HiddenAppSettings.config` and `HiddenAppSettings.Release.config` for secret app settings when in `Debug` and `Release` build configuration. Both have been added to `.gitignore`. These files contain the secret app settings sections used by `web.config` when the application is running.

*Security note: Do not check-in sensitive information into source control! This is one way of avoiding checking in secrets.*

Add a new file `HiddenAppSettings.config` to the root of `GAB.ImageProcessingPipeline.Web` and copy/paste in:

```xml
<?xml version="1.0"?>
<appSettings>
    <add key="APPINSIGHTS_INSTRUMENTATIONKEY" value="## APPLICATION INSIGHTS INSTRUMENTATION KEY ##"/>
    <add key="BlobStorage" value="## AZURE STORAGE CONNECTION STRING ##" />
    <add key="Endpoints.IngressFunction.BaseUrl" value="## INGRESS FUNCTION URL ##" />
    <add key="FunctionsKey" value="## FUNCTIONS KEY ##" />
</appSettings>
```

3. Repeat step 2 with new file: `HiddenAppSettings.Release.config`.

Continue with the next sections to find each app setting.

### Application Insights

We recommended that you create an **Application Insights** application. It will give you detailed information during troubleshooting later on when your application is deployed. 

1. In the [Azure Portal](https://portal.azure.com), click on **Create a resource** in the left menu. Select  **Application Insights**. 
2. Create with `name`: `nnuggab2018-<your initials>` and existing `resource group`: `nnug-gab2018-<your initials>`. If you haven't created a resource group yet, see the [Setup resources for the example solution](https://github.com/HenrikWM/NNUG_GAB2018/wiki/Setup-the-Azure-resources-for-the-example-solution) guide before proceeding. Leave the rest as default values.
3. Click on **Create**
4. Click on your Application Insights application when it's ready. 
5. Click on the **Overview** menu item on the left-hand side, and find the *Instrumentation Key* setting under **Essentials** and copy the GUID.
5. Paste the GUID into your `APPINSIGHTS_INSTRUMENTATIONKEY` app setting in `HiddenAppSettings.Release.config`.
6. Leave the app setting empty in `HiddenAppSettings.config` as Application Insights uses **DeveloperMode** locally.

### Azure Storage

#### Copy key1 connection string

1. In the [Azure Portal](https://portal.azure.com), navigate to your Storage Account `nnuggab2018<your initials>`.
2. Click on `Access keys` on the left-hand side menu and copy the **key1** **Connection String**.
3. Paste the connection string into your `BlobStorage` app setting in both config-files.

*Note: You could use separate Azure Storage accounts for local development and deployed application but for simplicity's sake we will use the same in both environments.*

#### Configure CORS

We need to allow the web app to do requests against Blob Containers in the Azure Storage resource. For simplicity we will just whitelist all origins. Don't do this for real-life production-use!

1. Click on `CORS` on the left-hand side menu.
2. Add the "Allow all" whitelist rule by entering:

```
Allowed origins: *
Allowed verbs: <select all>
Allowed headers`: *
Exposed headers`: *
Maximum age`: 3600
```

3. Click **Save**.

### Functions App Service url

1. In the [Azure Portal](https://portal.azure.com), navigate to your Functions App Service `nnuggab2018<your initials>functions`.
2. Find the **URL** setting and copy the URL.
3. Paste the URL into your `Endpoints.IngressFunction.BaseUrl` app setting in `HiddenAppSettings.Release.config`. 
4. In your `HiddenAppSettings.config`, use `http://localhost:7071`

### Functions key

#### Copy default key app setting

The functions are deployed with Function-authorization, meaning we can use a query string or a custom HTTP-header to send a key for authorizing the client's request. The application will use a custom header and get the key from the app setting you provide.

1. On the same page as the previous step, click on **Function App Settings**.
2. Under **Host Keys**, copy the `default` key.
3. Paste the key into your `FunctionsKey` app setting in `HiddenAppSettings.Release.config`.
4. Leave the `FunctionsKey` empty in `HiddenAppSettings.config` as it will not be used during local development.

#### Configure CORS

We need to allow the web app to do HTTP-requests against the functions. We will use a simple wildcard for now, do not run this in production-scenarios!

1. Click on the **Platform features** tab, and click on the **CORS** link under **API** title.
2. Delete the existing entries and add a new with only `*`.
3. Click **Save**.

## Add required configuration to GAB.ImageProcessingPipeline.Functions

1. Add a new file to the root of `GAB.ImageProcessingPipeline.Functions`: `local.settings.json` and paste in:

```json
{
    "IsEncrypted": false,
    "Values": {
        "AzureWebJobsStorage": "## AZURE STORAGE CONNECTION STRING ##",
        "AzureWebJobsDashboard": "## AZURE STORAGE CONNECTION STRING ##",
        "BlobStorage": "## AZURE STORAGE CONNECTION STRING ##",
        "CognitiveServicesSubscriptionKey": "## COGNITIVE SERVICES SUBSCRIPTION KEY ##",
        "CognitiveServicesApiRoot": "## API URL TO COGNITIVE SERVICES ##"
    }
}
```

Find the app settings values by going through the sections below.

### AzureWebJobsStorage, AzureWebJobsDashboard and BlobStorage

1. Find the connection string used in the section **Azure Storage**
2. Paste the connection string into the 3 app settings.

We will use the same connection string for simplicity.

### CognitiveServicesApiRoot

*Note: if you want to use the example solution and test *Azure Cognitive Services* and the *Computer Vision API*, continue. If not, skip this part.*

1. Navigate to [Cognitive Services](https://azure.microsoft.com/en-us/try/cognitive-services/)
2. Click on *Get API Key* next to *Computer Vision API*.
3. After accepting terms and landing on the next page, copy the **Endpoint** URL.
4. Paste the URL into your `CognitiveServicesApiRoot` app setting.

### CognitiveServicesSubscriptionKey

*Note: if you want to use the example solution and test *Azure Cognitive Services* and the *Computer Vision API*, continue. If not, skip this part.*

1. On the same page as step 4 in the previous section, copy the **Key 1**.
2. Past the key into your `CognitiveServicesSubscriptionKey` app setting.
