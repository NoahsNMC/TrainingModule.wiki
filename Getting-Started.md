## Getting Started  
Follow the instructions below to get up and running quickly.  
* [Set Up Development Area](#set-up-development-area)
### Set Up Development Area  
*  Download the Starter Folder
*  Open Visual Studio Code ([Click Here](https://code.visualstudio.com/) to download.)
*  From the toolbar, navigate to **File > Open > _(Starter Folder)_**  
### Adding SCSS  
*  Open VSCode Editor and Press **Ctrl+P** **(Command+P on Mac)**, type **ext install live-sass**
*  Create a folder named **.vscode** in the root of project.  
*  Inside of the .vscode folder create a json file named **settings.json**.  
*  Inside of the settings.json, paste the following key-value pairs:  
<pre>{
     "liveSassCompile.settings.formats":[
        {
            "format": "expanded",
            "extensionName": ".css",
            "savePath": "/css"
        },
        {
            "extensionName": ".min.css",
            "format": "compressed",
            "savePath": "/dist/css"
        }
    ],
    "liveSassCompile.settings.excludeList": [
       "**/node_modules/**",
       ".vscode/**"
    ],
    "liveSassCompile.settings.generateMap": true,
    "liveSassCompile.settings.autoprefix": [
        "> 1%",
        "last 2 versions"
    ]
}</pre>