## VSCode Integration

![Fixinator in VS Code](https://fixinator.app/img/demos/fixinator-vscode-box.gif)

Here's how you can setup VS Code to scan your CFML code for security vulnerabilities in with the click of a button using [Fixinator](https://fixinator.app/)

* [Install the Fixinator Client](https://github.com/foundeo/fixinator/wiki/Getting-Started)
* [Install the CommandBox VSCode Extension](https://marketplace.visualstudio.com/items?itemName=ortus-solutions.vscode-commandbox)
* Add a `box.json` file with a `scripts` entry (see below)

Here is an example `box.json` file with the `scripts` entry:

```
{
    "name":"fixinator-demo",
    "scripts": {
        "fixinator" : "fixinator severity=high"
    }
}
```

Once that is all setup you will be able to click the run button next to _fixinator_ in the CommandBox Tasks menu.