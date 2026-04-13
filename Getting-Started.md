## Step 1 - Obtain an API Key

Obtain an API Key by visiting: [https://fixinator.app/try/](https://fixinator.app/try/) 

## Step 2 - Download and Install CommandBox

### System Requirements

- **Operating System:** Windows, Mac or Linux
- **RAM**: 1GB
- **Disk Space**: 1GB

### Mac Users

If you are on a Mac with homebrew, simply run the following:

    brew install commandbox

If you do not use homebrew please follow the [CommandBox instructions](https://commandbox.ortusbooks.com/setup/installation).

### Windows

[Download](https://www.ortussolutions.com/products/commandbox#download) (`box.exe`) and add it to your system PATH (recommended) or just double click <code>box.exe</code>. See the CommandBox
[Installation Instructions](https://commandbox.ortusbooks.com/setup/installation) for details.

Select the _With JRE included_ version of commandbox if you do not already have Java installed on your computer. 

### Linux

Follow the CommandBox [Installation Instructions](https://commandbox.ortusbooks.com/setup/installation) for linux. If you are using a CI platform, see our [Fixinator CI Guide](https://github.com/foundeo/fixinator/wiki/Continuous-Integration-Guide) for example pipeline scripts.

### What is CommandBox?

CommandBox is a command line tool for CFML developers it is very powerful, fixinator uses it to write a command line tool to run scans. [Learn More about CommandBox here.](https://commandbox.ortusbooks.com/overview)

## Step 3 - Install the fixinator command

First make sure you have an API key (visit [https://fixinator.app](https://fixinator.app) ), and have installed `box` (also know as CommandBox, see Step 2 above for details).

Now you can install the `fixinator` CommandBox command by running: 

    box install fixinator

in your Terminal or Command Prompt

## Step 4 - Set your API key 

You can set the API key by running the following command:

    box config set modules.fixinator.api_key=YOUR_API_KEY

You can also set the API key by setting an environment variable named FIXINATOR_API_KEY

Note: If you have the enterprise version, you don't need to use an api key, see the _Fixinator Enterprise_ section below. 

## Step 5 - Scan Some Code

Now use the fixinator command to scan some code:

    box fixinator /some/folder

## Tips

**CommandLine Arguments**

Run `box help fixinator` to see a list of arguments, or view the [arguments list online here](https://github.com/foundeo/fixinator#command-line-arguments).

**Getting more results**

If you are not seeing many results, you can try changing the `confidence` level to `low` or `medium`. Fixinator defaults to `high` confidence mode which means it will have a very low false positive rate, but it will also skip over issues it is less confident about. To run a scan with `low` confidence try this:

    box fixinator confidence=low path=/some/folder

You should see more results.

**Getting less results**

If you are getting too many results you can try switching the `severity` mode to `high` or `medium`. The severity level defaults to `low` which means it will show issues which are `low`, `medium` or `high`. To see only `high` severity issues try this:

    box fixinator severity=high path=/some/folder 

You can also ignore files or folders by creating a `.fixinator.json` file or by using the `ignorePaths` command line argument. [Documentation](https://github.com/foundeo/fixinator/blob/master/README.md)

**Compatibility Scans**

Fixinator has the ability to run both security scans or compatibility scans. By default it runs a security scan, but you can run a compatibility scan by specifying the goals argument:

    box fixinator path=/some/folder goals=compatibility

You can run both compatibility and security at the same time by specifying both: `goals= security,compatibility` 

**Keep box running**

You can just run `box` or `box.exe` without any arguments and then you will have a CommandBox shell. From the `box` shell you can `cd` to a directory and run the `fixinator` command. It will be faster to keep the `box` shell open, rather than starting / stopping `box` each time you run a scan. 

## Troubleshooting

If you are getting the error:

    Command "fixinator" cannot be resolved.

Make sure you have run `box install fixinator`, and if you are still getting the error try running `box reload`.

Any other issues, please don't hesitate to [contact us](https://foundeo.com/contact/) 

## Fixinator Enterprise

If you are an enterprise customer, login to your your Foundeo account and download the latest Fixinator Enterprise zip.

Assuming your enterprise zip download was saved to `c:\fixinator\fixinator-enterprise-6.0.0.zip`, Run the following:

    box install c:\fixinator\fixinator-enterprise-6.0.0.zip 

Now the fixinator client will use your local copy of the Fixinator Enterprise Scanner, and it does not need to use our Cloud Scanning Server. You can also run Fixinator Enterprise as an API server, see `instructions.txt` in the zip file for setup instructions.


## More Info

Here are a few more guides you might find useful:

* [Video: Fixinator and FuseGuard](https://www.youtube.com/watch?v=mnWBb6Mm_pY) - this video is about an hour long and covers how to fix security vulnerabilities with Fixinator and how to block them with [FuseGuard](https://fuseguard.com/).
* [How Does Fixinator Work](https://github.com/foundeo/fixinator/wiki/How-Does-Fixinator-Work) - details about how fixinator works.
* **Continuous Integration Guides** - Run fixinator automatically whenever you commit code to your source control repository.
    * [Running Fixinator on Bitbucket](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-Bitbucket)
    * [Running Fixinator on Travis-CI](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-Travis-CI) (GitHub)
    * [Running Fixinator on CircleCI](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-CircleCI) (GitHub or Bitbucket)
    * [Running Fixinator on GitLab CI / CD](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-GitLab)
    * [Running Fixinator on Azure DevOps or TFS](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-Azure-DevOps-Pipelines-or-TFS) (GitHub, BitBucket, Azure Git, Any Git Repo, Any Subversion Repo)