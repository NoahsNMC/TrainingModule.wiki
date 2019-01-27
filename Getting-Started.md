## Getting Started  
Follow the instructions below to get up and running quickly.  
* [The Development Area](#the-development-area)  
* [Adding SCSS](#adding-scss)
* [Adding Bootstrap](#adding-bootstrap)
* [Finishing Touches](#finishing-touches)
### The Development Area
* Download the Starter Folder
* Open Visual Studio Code ([Click Here](https://code.visualstudio.com/) to download.)
* From the toolbar, navigate to **File > Open > _(Starter Folder)_**

> After downloading and opening the starter folder in visual studio, we can begin installing extensions which we will use to compile our SCSS and preview our site.
### Adding SCSS  
*  Open VSCode Editor and Press **Ctrl+P** **(Command+P on Mac)**, type **ext install live-sass**. This will also install the _Live Preview_ dependency extension.  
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
       ".vscode/**",
       "/bootsrap-4.2.1"
    ],
    "liveSassCompile.settings.generateMap": true,
    "liveSassCompile.settings.autoprefix": [
        "> 1%",
        "last 2 versions"
    ]
}</pre>
### Adding Bootstrap
* At the top of the styles.scss file, add the following line: <pre>@import "bootstrap-4.2.1/scss/bootstrap.scss";</pre>
### Finishing Touches
One more step before we can start building our site. Head back to index.html and add the following line inside of the `<head>` tag: 
```CSS
<link rel="stylesheet" href="/css/styles.css" type="text/css" />
```  
**NOTE** We are linking the css file (not the scss file) which was generated after compiling our scss.  

**After completing the steps above, you're index.html should look something like this**
```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title> <!-- Replace this with your own page title -->

    <!-- Stylesheets -->
    <link rel="stylesheet" href="/css/styles.css" type="text/css" />

</head>
<body>

    <header>
        <!-- Add navbar here -->

    </header>
    

    <main>
        <!-- Main page content here -->

    </main>


    <footer>
        <!-- Footer content -->
        
    </footer>
    
</body>
</html>
```