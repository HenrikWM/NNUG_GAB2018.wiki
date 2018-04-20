## Business scenario

You are a developer tasked with creating an image processing pipeline using Azure services. The customer wants you to create an ASP.NET web application for the users to upload images. The web app should immediately show processing status once the image has been received by the pipeline, and gets progress-feeback as each step completes processing. It is ok that the user has to wait until images are processed and shown, but the user should see the finished processed image as soon as possible. 

The customer wants the overall solution should be modular by design, so removing and adding modules should be quick and easy, without breaking or impacting other modules.

You choose Azure Functions and Azure Storage blob containers for the pipeline, as the functions are modular, trigger-based and can be chained together by having output from one function be an input-trigger for other functions. You find that polling for expected output from each processing step is a good approach, and that this "eventual-consistency" design-decision meets the requirements of the customer.

### The services

You start off with two services `GAB.ImageProcessingPipeline.Web` and `GAB.ImageProcessingPipeline.Functions` plus a shared utility library.

#### GAB.ImageProcessingPipeline.Web

An ASP.NET Web Application that handles the user interaction and uploads an image to the pipeline. 

You have created an `UploadController` that uploads the image to an `IngressFunction`. This function's job is to save the image as a blob in the blob container `imagepipeline-originals` so that this triggers other functions.

In the `Index` view for the `Index` action of your controller you have created JavaScript that triggers an Ajax-upload of the image to the `UploadFileAsync` action of the `UploadController`. As per the modular design requirement, you have created a separate Partial View for each processing module along with a separate module JavaScript-file.

To serve the JavaScript with configuration from the back-end you have decided to JavaScript-serialize the C#-class `JsConfig`, and create a config-object `imagePipelineApp` at page load in `_Layout.cshtml`.

#### GAB.ImageProcessingPipeline.Functions

An Azure Functions project with functions used in the pipeline.

`IngressFunction` receives the HTTP-POST from the ASP.NET Web Application with the user's image, and saves it as a blob to blob container `imagepipeline-originals`.

`ExifFunction` is a function that extracts image EXIF-data. It received a `BlobTrigger` when the image blob appears in the `imagepipeline-originals` and saves extracted EXIF-data to a json-file in the `imagepipeline-exif` blob container.

`ScalerFunction` is a function that scales the image into 3 different image dimensions. It also gets triggered by a blob appearing in `imagepipeline-originals`. It outputs an image-blob for each image-dimension into the blob containers: `imagepipeline-scaled-lg`, `imagepipeline-scaled-md` and `imagepipeline-scaled-sm`.

#### GAB.ImageProcessingPipeline.Common

A utility library with helper-classes for configuration, function processing, Azure Storage etc. 

It also has a set of helper-classes for image manipulation such as image re-sizing, apply color-matrixes and more.

## Assignments

*Tip: Make sure you are logged-in with your Azure-account in Visual Studio before you begin.*

### Get started

Clone the repository and check out the `start-here` branch.

The `master` branch contains a final solution reference if you need inspiration or get stuck. It contains example functions for: image scaling, EXIF-extraction, image matrixes, Cognitive Services tags & categories and more.

## Assignment 1 - Deploying the web app and functions to Azure

**Take-away**: You will have published the ASP.NET MVC web application and Azure Functions to Azure using Web Deploy from Visual Studio. 

**Goal**: Your can access the web app at [https://nnuggab2018???web.azurewebsites.net](https://nnuggab2018???web.azurewebsites.net) (replacing '???' with your initials), and uploading images returns processed images from the functions pipeline.

### Create the Azure resouces

Follow the [guide for creating the required Azure resources](https://github.com/HenrikWM/NNUG_GAB2018/wiki/Create-Azure-resources) using Powershell and ARM-templates.

### Configure app settings

Follow the [guide for configuring the app settings](https://github.com/HenrikWM/NNUG_GAB2018/wiki/Configure-app-settings) for local and Azure environments.

### Deploy to Azure

Follow the [guide for deploying to Azure](https://github.com/HenrikWM/NNUG_GAB2018/wiki/Deploy-from-Visual-Studio). 

When complete, try accessing your deployed web app and test it by uploading an image.

## Assignment 2 - xx

## Assignment 3 - xx

## Assignment 4 - xx

## Challenges

### Polling - the best we can do?

**Take-away**: You have learnt about other approaches to get a resource once it's ready to be served to the user.

**Goal**: User sees processed images quicker as you have designed a more efficient solution that does not rely on polling for the image.

Polling is a way of checking if an expected resource is available at a given interval. One might poll at fixed intervals or try intervals with exponential back-off to not hit the server with fixed waves of requests. 

The customer wants the user to see processed image as *soon as possible*. What other alternatives to polling are there? Can the web app get a notification immediately when the processing of the image is complete, and render the image? 