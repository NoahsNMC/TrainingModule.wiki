![](https://img.shields.io/github/issues/NoahsNMC/TrainingModule.svg)
![](https://img.shields.io/github/forks/NoahsNMC/TrainingModule.svg)
![](https://img.shields.io/github/stars/NoahsNMC/TrainingModule.svg)
![](https://img.shields.io/github/license/NoahsNMC/TrainingModule.svg)
![](https://img.shields.io/twitter/url/https/github.com/NoahsNMC/TrainingModule.svg?style=social)

**Welcome** to the Training Module! Within these wiki pages, you'll find everything that you need to get started with our training on Bootstrap, SASS, and Google Firebase. There is also a video tutorial is also [available here](https://youtu.be/bbPhHLjUYe0).  

**Before we start**, keep these few things in mind:
1. Any code that we use as a reference will look like this: `<p>Hello World!</p>`
2. To use Google Firebase, you will need a Google Account.
3. This course assumes you already have a basic understanding of Web Development (HTML, CSS, etc.)

## Table of Contents
* [Module Overview](#module-overview)
* [Introduction to Bootstrap](#introduction-to-bootstrap)
* [Introduction to SASS](#introduction-to-sass)
* [Introduction to Google Firebase](#introduction-to-google-firebase)
* [What's Next?](#whats-next)
* [Creators](#creators)

## Module Overview

This training module will cover the basics of **Bootstrap 4, SASS CSS Precompiler,** and **Google Firebase**. Our focus is on using Bootstrap to enhance mobile/responsive web development, incorporating SASS to override Bootstrap classes and create custom styles, and deploying your website to Firebase. 

**Here is what to expect in this module:**  
1. An introduction to Bootstrap, SASS, and Firebase.
2. A demonstration on how to use each technology in website development.
3. A final project/assessment to test your knowledge. 

We also include live examples, sample code, and links to supplementary resources in this training. By the end of this module *&mdash; given that you followed our tutorials and completed the assignment &mdash;* you will have your own live, custom website that was built with Bootstrap and SASS. 

**Our Five Learning Objectives are:**
1. Students will demonstrate an understanding of Sass.
2. Students will demonstrate an understanding of Bootstrap.
3. Students will setup a local development environment.
4. Students will create a SPA using HTML, Sass, and Bootstrap.
5. Students will deploy a SPA using Google Firebase.

## Introduction to Bootstrap

**Bootstrap** is a front-end framework for building **responsive** and **mobile** websites. It contains precompiled style sheets with thousands of CSS styles for HTML elements.

There are several ways to start using Bootstrap:
1. Download the compiled CSS and JS files
2. Download the source files
3. Use Bootstrap's CDN
4. Download Bootstrap through a Package Manager (e.g. NuGet, NPM)

Once you have access to Bootstrap in your project, applying the styles to your HTML elements is as easy as:
```HTML 
<div class="jumbotron">This div has Bootstrap's Jumbotron styles!</div>
```  

[Learn more about Bootstrap](https://getbootstrap.com/docs/4.1/getting-started/introduction/)

## Introduction to SASS
**SASS**, which stands for Syntactically Awesome Stylesheets, is a CSS Preprocessor that enhances traditional CSS programming. It enabled developers to use several programming concepts in styling a website, such as variables, operators, imports, and more.

To be clear, HTML files still need to ```<link>``` to a pure a CSS file because the browser cannot render SASS styles. Therefore, your SASS file(s) must be compiled into a CSS file. Then what's the purpose of SASS? It is meant to speed up CSS programming with features that make development easier.

Here is a brief example of SASS variables and operators:
```SCSS
$color: #eee;
$margin: 1024/2;

body{
    color: $color;
    margin: $margin;
}
```

[Learn more about SASS](https://sass-lang.com/guide)

## Introduction to Google Firebase
**Google Firebase** is a free platform for web application development. It provides users with a database, hosting, authentication, file storage, and several other features.

In order to start using Firebase, you'll need a Google Account, but other than that, it is free to use! To deploy your website, all you'll need to do is run a couple commands, but we will discuss that and walk you through it at a later point in this tutorial.

[Learn more about Google Firebase](https://firebase.google.com/)

## What's Next?
You've reach the end of the Home page! In this page, we gave a brief overview of our Training Module and introduced three technologies: Bootstrap, SASS, and Google Firebase. 

**So what's next**? Actually &mdash; it's up to you. If you have questions, visit our [FAQ page](https://github.com/NoahsNMC/TrainingModule/wiki/FAQ). On the other hand, if you want to walk through our tutorial on how to [Get Started](https://github.com/NoahsNMC/TrainingModule/wiki/Getting-Started), you could do that as well. 

We also have a [Live Demo](https://cit280-training-module.firebaseapp.com/) that illustrates the use of Bootstrap and SASS in a website. If you click the **Our-Theme** tab, you can see a live Bootstrap template that demonstrates what Bootstrap is capable of in web design.

## Creators  
This Training Module was created by:  
>[Cati Kujawski](https://github.com/kujawsc)  
[Noah Osterhout](https://github.com/NoahFlowa)  
[Richie Tarkowski](https://github.com/tarkowr)  
[Scott Peterson](https://github.com/peter610)  
[Connor Hansen](https://github.com/hansenconnor)  