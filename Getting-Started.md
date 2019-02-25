## Step 1 - Obtain an API Key

Obtain an API Key by visiting: [https://fixinator.app](https://fixinator.app) 

## Step 2 - Download and Install Commandbox

If you are on a Mac with homebrew, simply run the following:

    brew install commandbox

For Windows, Linux or Mac's without homebrew please follow the instructions below

[Installation Instructions](https://commandbox.ortusbooks.com/setup/installation)

[Download](https://www.ortussolutions.com/products/commandbox#download)

[What is CommandBox???](https://commandbox.ortusbooks.com/overview)

## Step 3 - Install the fixinator command

First make sure you have an API key (visit [https://fixinator.app](https://fixinator.app) ), and have installed `box` (also know as CommandBox, see Step 2 above for details).

Now you can install the `fixinator` commandbox command by running: 

    box install fixinator

in your Terminal or Command Prompt

## Step 4 - Set your API key 

You can set the API key by running the following command:

    box config set modules.fixinator.api_key=YOUR_API_KEY

You can also set the API key by setting an environment variable named FIXINATOR_API_KEY

## Step 5 - Scan Some Code

Now use the fixinator command to scan some code:

    box fixinator path=/some/folder
