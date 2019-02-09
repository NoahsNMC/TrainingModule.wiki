## Table of Contents 
Follow the instructions below to get up and running quickly.  
* [What's Included](#whats-included)
* [The Development Area](#the-development-area)  
* [Adding SCSS](#adding-scss)
* [Adding Bootstrap](#adding-bootstrap)
* [Finishing Touches](#finishing-touches)  
* [Viewing the website](#viewing-the-website)  
* [Adding Content](#adding-content)  
* [Hosting](#hosting)  
* [Deployment](#deployment)  
* [Lab/Assessment](#labassessment)
### What's Included  
Within the [Starter Folder](https://github.com/NoahsNMC/Training-Module-Starter) you'll find the following directories and files, logically grouping common assets and providing both compiled and minified variations. You'll see something like this:  
<pre>TrainingModule-master
├── LICENSE
├── README.md
├── bootstrap
│   ├── CNAME
│   ├── CODE_OF_CONDUCT.md
│   ├── Gemfile
│   ├── Gemfile.lock
│   ├── LICENSE
│   ├── README.md
│   ├── _config.yml
│   ├── build
│   ├── composer.json
│   ├── dist
│   │   ├── css
│   │   └── js
│   ├── js
│   │   ├── dist
│   │   ├── src
│   │   └── tests
│   ├── nuget
│   │   ├── MyGet.ps1
│   │   ├── bootstrap.nuspec
│   │   └── bootstrap.sass.nuspec
│   ├── package-lock.json
│   ├── package.js
│   ├── package.json
│   ├── scss
├── css
│   ├── style.css
│   └── style.css.map
├── index.html
├── our-theme
└── style.scss</pre> 
### The Development Area
* [Download the Starter Folder](https://github.com/NoahsNMC/Training-Module-Starter) if you have not done so.
* Open Visual Studio Code ([Click Here](https://code.visualstudio.com/) to download).
* From the toolbar, navigate to **File > Open > _(Starter Folder)_**.

> After downloading and opening the starter folder in Visual Studio, we can begin installing extensions which we will use to compile our SCSS and preview our website.

### Adding SCSS  
*  Open VSCode Editor and Press **Ctrl+P** **(Command+P on Mac)**, type **ext install live-sass**. Then, in the left sidebar, click on the **install** button that is next to the extension. This will also install the _Live Preview_ dependency extension which we will use to preview our site in a browser.  
*  Create a folder named **.vscode** in the root of project.  
*  Inside of the .vscode folder create a json file named **settings.json**.  
*  Inside of the settings.json, paste the following key-value pairs in **Workspace Settings**:  
``` JSON
{
    "liveSassCompile.settings.formats":[
    {
        "format": "expanded",
        "extensionName": ".css",
        "savePath": "/css"
    }
   ],
   "liveSassCompile.settings.excludeList": [
      "**/node_modules/**",
      ".vscode/**"
   ],
   "liveSassCompile.settings.includeItems": [
       "./styles.scss",
   ],
   "liveSassCompile.settings.generateMap": false,
   "liveSassCompile.settings.autoprefix": [
       "> 1%",
       "last 2 versions"
   ]
}
```
### Adding Bootstrap
* After the `/* Import Bootstrap */` comment in **styles.scss**, add the following: 
```CSS
    @import "./bootstrap-4.2.1/scss/bootstrap.scss";
```
### Finishing Touches
One more step before we can start building the website. In **index.html** add the following in the `<head>` tag: 
```HTML
    <!-- Compiled CSS -->
    <link rel="stylesheet" href="/css/styles.css" type="text/css" />
```
Then add the following at the bottom of **index.html** before the closing `</body>` tag:
```HTML
    <!-- jQuery -->
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>

    <!-- Popper JS -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.6/umd/popper.min.js" integrity="sha384-wHAiFfRlMFy6i5SRaxvfOCifBUQy1xHdJ/yoi7FRNXMRBu5WHdZYu1hA6ZOblgut" crossorigin="anonymous"></script>

    <!-- Bootstrap JS -->
    <script src="./bootstrap-4.2.1/dist/js/bootstrap.min.js"></script>
```
**NOTE** We are linking the CSS file (not the SCSS file) which will be generated after compiling our SCSS.  

**After completing the steps above, your index.html should look something like this:**
```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title> <!-- Replace this with your own page title -->

    <!-- Compiled CSS -->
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
    <!-- jQuery -->
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>

    <!-- Popper JS -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.6/umd/popper.min.js" integrity="sha384-wHAiFfRlMFy6i5SRaxvfOCifBUQy1xHdJ/yoi7FRNXMRBu5WHdZYu1hA6ZOblgut" crossorigin="anonymous"></script>

    <!-- Bootstrap JS -->
    <script src="./bootstrap-4.2.1/dist/js/bootstrap.min.js"></script>
</body>
</html>
```  
### Viewing the Website  
In the blue bar at the bottom of the editor window, click **Watch Sass**. Then, click **Go Live**. Your default browser should open a window on localhost and display the website.  

### Adding Content  
Now that your development environment is setup, you can begin building the website. In this section, we'll show you how to use Bootstrap and SASS to reduce the amount of CSS you would have to write.  

To start using Bootstrap (now that you have it downloaded), you can reference its classes in your HTML:  
```html
<div class = "container-fluid"> Text </div>
```   
To reference more than one class in an element, just separate the classes with a space:  
```html
<div class = "alert alert-primary"> More Text </div>
```  
Now that you know how to apply Bootstrap styles to your HTML elements, the only problem is knowing which one of **thousands** of styles to choose from. Luckily for you, our [Demo Website](https://cit280-training-module.firebaseapp.com/) can introduce you to some of these styles and help you in selecting which one to use. If you want to look through more advanced Bootstrap styles, see the [Official Documentation](https://getbootstrap.com/docs/4.1/components/alerts/).  

Next, if you have some Bootstrap styles/variables that you want to overwrite, we can use SASS.  

Open **styles.scss** and reference the Bootstrap class or variable that you wish to overwrite. Then, change the value of the variable, or change properties within the class to customize it. Make sure that you type all of your code **above** the Bootstrap import:
```scss
//Overwrite the Bootstrap "primary" and "success" colors
$theme-colors: (
    "primary": #282828,
    "success": #eee
);

//Import Bootstrap
@import './bootstrap-4.2.1/scss/bootstrap.scss';

//Overwrite the Bootstrap "container" class
.container{
    font-size: 2em;
    padding: 100px;
}
```  
> **To overwrite Bootstrap's colors:** Use `$theme-colors` to reference Bootstrap color variables, type the variable's name in quotes `"primary":`, and then assign it a new value `#282828`. **This Sass code must be above the Bootstrap import.** 

> **To overwrite Bootstrap styles:** Reference the Bootstrap class `.container` and assign one or more of its properties `font-size:` a new value `2em`. **This Sass code must be below the Bootstrap import.**   

Once you've added these styles, save **styles.scss** (which should compile it to a styles.css file if you are using Watch Sass) and check out the changes in your browser. It's that easy!

### Hosting  
We will be using Google Firebase to deploy our website. To use Firebase, we will need to install Node.js and npm (node package manager).  

**Before proceeding, [click here](https://nodejs.org/dist/v10.15.1/node-v10.15.1-x64.msi) to download and install Node.Js**  

Once you have installed node, open a command prompt and enter the following `npm install -g firebase-tools`  
This will install the firebase CLI (Command Line Interface) which we will use to deploy our website.  

* Navigate to the starter folder from the command line `cd /downloads/starter-folder/`  
* Type `firebase login` and, when prompted, login using your Google account.

#### Having trouble? Some browsers handle authentication differently. [Click here](https://github.com/NoahsNMC/TrainingModule/wiki/FAQ#q-why-isnt-my-browser-authenticating) to view common issues as well as potential solutions.

* After logging in, type `firebase init` then, using the arrow keys, select the 'Hosting' option and press Spacebar. Then hit Enter.  
* Using the arrow keys, select `[create a new project]`  
* When you are prompted to select your project directory, enter `/`. This will tell Firebase that your public facing directory is the root directory of the project. Typically, you use a folder titled 'public' or 'public_html'.  
* Enter `N` when prompted to configure as a single page web app  
* Enter `N` when prompted to overwrite index.html  
* The project is now initialized. From your web browser, open [https://console.firebase.google.com](https://console.firebase.google.com) and login using your student email.  
* Create a new project, enter a project name, then scroll down and accept the terms and click `Create Project`  
* From your console window, enter `firebase use --add` and select your newly created project from the list.  
* Enter a project alias (this can be whatever you'd like).  

### Deployment  
* From your console window, run `firebase deploy`. **That's it!!!**

Copy and paste the hosting URL into your browser and check out your cool new site :sunglasses:

### Lab/Assessment
Now that you know how to build and deploy a website, we have a short assessment for you! You can start from scratch or use the website that you just created. All that we are looking for is your ability to apply several Bootstrap styles in HTML, override some variables and styles in Sass, and then deploy the website to Firebase. For the assessment's detailed requirements, see our [rubric](https://drive.google.com/open?id=1uVpfsP_VH8ZpROUdTDr5NxLI5dWEg0q-luJeknJ2YtQ).