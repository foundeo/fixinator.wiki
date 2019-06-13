There are many ways to configure Jenkins to run Fixinator to scan your ColdFusion / CFML code for security vulnerabilities. In this guide we will use a Jenkins Pipeline with a `Jenkinsfile` in the SCM.

![running fixinator on Jenkins](https://fixinator.app/img/demos/fixinator-jenkins-pipeline-small.gif "Setting up Fixinator to run in Jenkins Pipelines")

🎥 Watch [_Running Fixinator on Jenkins_ on YouTube](https://www.youtube.com/watch?v=HNJpUtatrw8)

## Configure a FIXINATOR_API_KEY Credential

> This step is not necessary if you are running the Fixinator Enterprise Edition to run the scan locally

Jenkins allows us to store the fixinator API key in a secure manner using its credential store. This prevents they key from being accidentally output in the build logs, and generally protects it as a secret.

1. In the main Jenkins menu click on **Credentials**
2. Next click on the Jenkins **(global)** scope
3. Click **Add Credentials** from the left menu
4. Under _Kind_ select **Secret text**
5. Under _Secret_ paste in your Fixinator API Key
6. Under _ID_ enter `FIXINATOR_API_KEY`
7. Enter a description and click **OK**

## Add a Jenkinsfile

In the next step we will configure Jenkins to look for a file called `Jenkinsfile` in the root of your source code repository. This Jenkinsfile is designed to run on a linux / unix based executor, if you are running on a windows based executor you will need to change the `sh` lines to `bat` lines.

Create a file called `Jenkinsfile` in the root of your source code repository with the following:

```
pipeline {
    agent any
    environment {
        FIXINATOR_API_KEY     = credentials('FIXINATOR_API_KEY')
        CI = 1
    }
    stages {
        stage('Fixinator') {
            steps {
              sh 'if [ ! -f /tmp/box ]; then curl -L -o /tmp/box.zip https://www.ortussolutions.com/parent/download/commandbox/type/bin; fi'
              sh 'if [ ! -f /tmp/box ]; then unzip /tmp/box.zip -d /tmp/; fi'
              sh 'chmod a+x /tmp/box'
              sh '/tmp/box install fixinator'
              sh '/tmp/box fixinator path=. confidence=high resultFormat=junit resultFile=./fixinator-report.xml'
            }
        }
    }
    post {
        always {
            junit '**/fixinator-report.xml'
        }
    }
}
```

## Create or modify a Pipeline 

If you already have an existing pipeline you can use the following to merge into your existing pipeline, otherwise you can follow these steps to create a new pipeline.

1. From the main Jenkins menu select **New Item**
2. Enter a **Name**, and select **Pipeline** as the type
3. Click on the Pipeline tab
4. Under _Definition_ select **Pipeline script from SCM**
5. Enter your Git or Subversion repository details
6. Under _Script file_ make sure it says **Jenkinsfile**
7. Click Save

You should now have a working pipeline that executes Fixinator on your source code. Click the Build Now button to test it out.

## Setup Build Triggers

At this point you probably don't want to have to click Build Now every time you want your pipeline to run, you can set it up to run every time time code is committed, or on a scheduled basis.

## Fixinator Enterprise Edition

If you want your scan to take place fully on your own servers without using the Fixinator Cloud based scanning API, then you need to use the _Enterprise Edition_ of Fixinator. It can run fully isolated without transmitting anything over the internet. Here is a sample `Jenkinsfile` for the Enterprise Edition:

```
pipeline {
    agent any
    environment {
        FIXINATOR_API_KEY     = enterprise
        CI = 1
        FIXINATOR_API_URL = http://127.0.0.1:48443/scan/
    }
    stages {
        stage('Fixinator') {
            steps {
              sh 'if [ ! -f /tmp/box ]; then curl -L -o /tmp/box.zip https://www.ortussolutions.com/parent/download/commandbox/type/bin; fi'
              sh 'if [ ! -f /tmp/box ]; then unzip /tmp/box.zip -d /tmp/; fi'
              sh 'chmod a+x /tmp/box'
              sh 'if [ ! -f /tmp/fixinator-enterprise.zip ]; then curl -L -o /tmp/fixinator-enterprise.zip https://your-server.example.com/fixinator-enterprise.zip; fi'
              sh 'if [ ! -f /tmp/fixinator-enterprise/]; mkdir /tmp/fixinator-enterprise/ ;fi'
              sh 'if [ ! -f /tmp/fixinator-enterprise/version.txt ]; then unzip /tmp/fixinator-enterprise.zip -d /tmp/fixinator-enterprise/; fi
              sh 'cd /tmp/fixinator-enterprise/app/'
              sh '/tmp/box server start port=48443'
              sh 'cd $WORKSPACE'
              sh '/tmp/box install fixinator'
              sh '/tmp/box fixinator path=. confidence=high resultFormat=junit resultFile=./fixinator-report.xml'
              sh 'cd /tmp/fixinator-enterprise/app/'
              sh '/tmp/box server stop'
            }
        }
    }
    post {
        always {
            junit '**/fixinator-report.xml'
        }
    }
}
```

Note that in this example it is reaching out to a local HTTPS server `https://your-server.example.com/fixinator-enterprise.zip` to fetch the enterprise edition. It is still calling out to the internet to download commandbox, and to install the latest fixinator command from ForgeBox (`box install fixinator`). It is possible avoid that if you are on an _air gapped_ network, by placing those assets on a server within your network as well. You can contact Foundeo Inc. for assistance on how to set that up.
