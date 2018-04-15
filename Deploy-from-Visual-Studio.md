# Deploy from Visual Studio

## Local deploy

Before

1. In Visual Studio, right-click on the solution and select **Set StartUp Projects**
2. Select **Multiple startup projects**.
3. `GAB.ImageProcessingPipeline.Functions` should have Action `Start without debugging`.
4. `GAB.ImageProcessingPipeline.Web` should have Action `Start`.
5. Click **Ok** and press F5.
6. In a browser, navigate to `http://localhost:52116/Upload` and try uploading an image.

*Helpful tip: open dev-console and watch log messages output progress and status*

7. Images will start to appear as they are processed. Also, look in the Azure Functions command-window to see output from the functions as they process the images.

## Azure deploy

## Deploy GAB.ImageProcessingPipeline.Web

## Deploy GAB.ImageProcessingPipeline.Functions

In order to run the functions in Azure we'll need to specify the Release settings.

1. In Visual Studio, right-click on the `GAB.ImageProcessingPipeline.Functions` project and select **Publish**
2. In the **Pick a publish target** window select **Select Existing**, find your `nnuggab2018<your initials>functions` app service.
3. Click on **Manage Application Settings**.
4. Add each of the app settings from your `local.settings.json`.

*Helpful tip: since this dialog has some UX-issues, have a separate file open with `local.settings.json` for easier copy-pasting.*

Now that the settings are ready, deploy by clicking on **Publish**.
