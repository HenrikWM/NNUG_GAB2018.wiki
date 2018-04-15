# Deploying the services from Visual Studio

Make sure you have configured [the required app settings](https://github.com/HenrikWM/NNUG_GAB2018/wiki/Configure-app-settings) on both `GAB.ImageProcessingPipeline.Web` and `GAB.ImageProcessingPipeline.Functions` before proceeding.

## Local deploy

In order to run locally and debugging the web app and functions, we can run with multiple startup-projects and have the debugger attached to the one to debug.

1. In Visual Studio, right-click on the solution and select **Set StartUp Projects**
2. Select **Multiple startup projects**.
   * `GAB.ImageProcessingPipeline.Functions` should have **Action**: `Start without debugging`.
   * `GAB.ImageProcessingPipeline.Web` should have **Action**: `Start`.
5. Click **Ok** and press F5.
6. In a browser, navigate to `http://localhost:52116/Upload` and try uploading an image.

Images will start to appear as they are processed. Also, look in the Azure Functions command-window to see output from the functions as they process the images.

### Debugging tips

* Open the dev-console in your browser and watch log messages output progress and status
* Watch the Azure Functions command-window for logging output from the functions when debugging
* Click on the **Application Insights** button at the top-toolbar to get instrumentation for `GAB.ImageProcessingPipeline.Web` in the current debugging-session.

## Azure deploy

## Deploy GAB.ImageProcessingPipeline.Web

In order to publish the web app we need to create a Publish Profile:

1. In Visual Studio, right-click on the `GAB.ImageProcessingPipeline.Functions` project and select **Publish**
2. In the **Pick a publish target** window select **Select Existing**, find your `nnuggab2018<your initials>web` app service.

Deploy by clicking on **Publish**.

## Deploy GAB.ImageProcessingPipeline.Functions

In order to publish the functions we need to create a Publish Profile and specify Release settings:

1. In Visual Studio, right-click on the `GAB.ImageProcessingPipeline.Functions` project and select **Publish**
2. In the **Pick a publish target** window select **Select Existing**, find your `nnuggab2018<your initials>functions` app service.

The Publish Profile has been created. Now to add the required app settings:

1. Click on **Manage Application Settings**.
2. Copy each of the app settings from your `local.settings.json`.
   * *Helpful tip: since this dialog has some UX-issues, have a separate file open with `local.settings.json` for easier copy-pasting.*
3. Click **Ok**.

Now that the settings are ready, deploy by clicking on **Publish**.
