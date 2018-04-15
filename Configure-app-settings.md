# Configuring required app settings

This section will guide you through setting up the applications with required configuration in order to run locally and when deployed in Azure, i.e. the `Debug` and `Release` build configurations.

## Add app settings for GAB.ImageProcessingPipeline.Web

For this ASP.NET MVC web app we use `HiddenAppSettings.config` and `HiddenAppSettings.Release.config` for secret app settings when in `Debug` and `Release` build configuration. Both have been added to `.gitignore`. These files contain the secret app settings sections used by `web.config` when the application is running.

*Security note: Do not check-in sensitive information into source control! This is one way of avoiding checking in secrets.*

1. In Visual Studio, open the solution file: `src\ImageProcessingPipeline\GAB2018.sln`.
2. Add a new file to the root of `GAB.ImageProcessingPipeline.Web`: `HiddenAppSettings.config` and paste in:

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

### Add publish profile for Release

1. In Visual Studio, right-click on the `GAB.ImageProcessingPipeline.Web` project and select **Publish**
2. In the **Pick a publish target** window select **Select Existing**, find your `nnuggab2018<your initials>web` app service.
3. Click **Publish** to publish the web app.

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

### Add publish profile and app settings for Release

1. In Visual Studio, right-click on the `GAB.ImageProcessingPipeline.Functions` project and select **Publish**
2. In the **Pick a publish target** window select **Select Existing**, find your `nnuggab2018<your initials>functions` app service.
3. Click on **Manage Application Settings**.
4. Add each of the app settings from your `local.settings.json`.

*Helpful tip: since this dialog has some UX-issues, have a separate file open with `local.settings.json` for easier copy-pasting.*

5. Click **Publish** to publish the functions.

## Run the apps locally

1. In Visual Studio, right-click on the solution and select **Set StartUp Projects**
2. Select **Multiple startup projects**.
3. `GAB.ImageProcessingPipeline.Functions` should have Action `Start without debugging`.
4. `GAB.ImageProcessingPipeline.Web` should have Action `Start`.
5. Click **Ok** and press F5.
6. In a browser, navigate to `http://localhost:52116/Upload` and try uploading an image.

*Helpful tip: open dev-console and watch log messages output progress and status*

7. Images will start to appear as they are processed. Also, look in the Azure Functions command-window to see output from the functions as they process the images.

## Run the apps remote

1. 