## Obtain an API Key

Visit: [https://fixinator.app](https://fixinator.app) 

## Download and Install Commandbox

[Installation Instructions](https://commandbox.ortusbooks.com/setup/installation)

[Download](https://www.ortussolutions.com/products/commandbox#download)

## Install the fixinator command

Install the `fixinator` commandbox command by running: 

    box install fixinator

in your Terminal or Command Prompt

## Set your API key 

You can set the API key by running the following command:

    box config set modules.fixinator.api_key=YOUR_API_KEY

You can also set the API key by setting an environment variable named FIXINATOR_API_KEY

## Scan Some Code

Now use the fixinator command to scan some code:

    box fixinator path=/some/folder
