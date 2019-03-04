You can setup your Travis CI build script to run the `fixinator` command to test your code for ColdFusion / CFML security vulnerabilities. 

## Set the FIXINATOR_API_KEY Environment Variable in Travis CI

1. Go to the travis-ci page for your repository
2. Click on _Settings_ under the _More Options_ drop down
3. Under _Environment Variables_ enter `FIXINATOR_API_KEY` as the name, and your API Key as the value. Be sure that _Display Value in Build log_ is turned off, and click _Add_

## Create or Add to a .travis.yml

Here is a sample `.travis.yml` file:

```
language: java
sudo: false
jdk:
- oraclejdk8
before_install:
- curl --location -o /tmp/box.zip https://www.ortussolutions.com/parent/download/commandbox/type/bin
- unzip /tmp/box.zip -d /tmp/
- chmod a+x /tmp/box
install:
- /tmp/box install fixinator
script:
- /tmp/box fixinator path=. confidence=high
```

If any issue are found the travis build will fail. Here's an [example of a build that is failing](https://travis-ci.org/foundeo/cfml-security-training/builds/496707452) because it doesn't pass the Fixinator scan (it is a repository Foundeo uses for security training so it is full of holes).

### Add a Fixinator Badge

Please consider adding a fixinator badge to your repository README.

Example:

[![Scanned with Fixinator](https://fixinator.app/img/fixinator-badge.svg)](https://fixinator.app/)

Markdown Code:

    [![Scanned with Fixinator](https://fixinator.app/img/fixinator-badge.svg)](https://fixinator.app/)