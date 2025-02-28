Setting up [Fixinator](https://fixinator.app/) to scan your code for security issues every time code is committed to your ColdFusion / CFML source code repository requires the use of a Continuous Integration (CI) tool. There are many tools to choose from and we've created instructions for many of the popular tools.

## Selecting a CI Tool

There are a few considerations when choosing a tool, in many cases your version control platform may have a CI tool built in. BitBucket provides Bitbucket Pipelines, GitLab has GitLab Pipelines, GitHub has Github Actions. Then there are CI tools that run standalone, examples include TravisCI, CircleCI, and Jenkins.

If you need to run CI on your own servers (not in the cloud) then you might consider using something like Jenkins or Microsoft Team Foundation Server (TFS).

## Fixinator CI Integration Guides

Here are a few popular integrations, if your CI tool is not listed we'd be happy to [help guide you](https://foundeo.com/contact/).

* [Running Fixinator on Bitbucket](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-Bitbucket)
* [Running Fixinator on Github Actions](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-Github-Actions)
* [Running Fixinator on GitLab CI / CD](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-GitLab)
* [Running Fixinator on Azure DevOps or TFS](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-Azure-DevOps-Pipelines-or-TFS) (Any Git or Subversion Repository)
* [Running Fixinator on AWS CodeBuild](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-AWS-CodeBuild) (GitHub, BitBucket or AWS CodeCommit)
* [Running Fixinator on Jenkins](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-Jenkins) (Any Git or Subversion Repository, Run Locally)
* [Running Fixinator on Travis-CI](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-Travis-CI) (GitHub)
* [Running Fixinator on CircleCI](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-CircleCI) (GitHub or Bitbucket)
* [Running Fixinator on TeamCity](https://github.com/foundeo/fixinator/wiki/Running-Fixinator-on-TeamCity) (Run Locally any Git, Mercurial or Perforce repository)

## What if I don't use Version Control?

You can still use some CI solutions even if you don't use version control (though we strongly recommend using version control). However the easiest way to run fixinator on an automated basis if you don't use version control is by setting up a scheduled task. See the next section for details on setting up the scheduled task.

## Running Fixinator as a Scheduled Task

You can download our [Fixinator Runner](https://github.com/foundeo/fixinator-runner) app and configure it scan your code and send you an email with a PDF report every day, week, month, quarter or whatever you prefer. 

