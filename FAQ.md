# Frequently Asked Questions - CIT280 Training Module

#### Q: How can I override Bootstrap variables?
Bootstrap has a [theming page](https://getbootstrap.com/docs/4.2/getting-started/theming/) on their website that explains this process in detail.

You may also [view the _variables.scss file](https://github.com/twbs/bootstrap-sass/blob/master/assets/stylesheets/bootstrap/_variables.scss) included inside of Bootstrap's source files that contains all of the variables which may be overridden. 

#### Q: Why isn't my browser authenticating?
Browsers handle permissions and authentication differently.  

If you are on edge, refresh the authentication window if it glitches or gets stuck.

Alternatively, or if refreshing the auth window does not resolve the issue, try changing your default browser. We recommend <a href="https://www.google.com/chrome/">Google Chrome<a/>.

#### Q: Where can I learn more about Bootstrap/SASS? 
We recommend visiting [Bootstrap's Website](https://getbootstrap.com/docs/4.2/getting-started/introduction/) or following a [Bootstrap Tutorial on YouTube](https://www.youtube.com/playlist?list=PL41lfR-6DnOovY0t3nBg8Zb6aqm_H70mR) to learn more about Bootstrap.
W3Schools also has an in-depth tutorial on [Bootstrap 4](https://www.w3schools.com/bootstrap4/).  

To learn more about SASS, we recommend looking through the [Official SASS Documentation](http://sass-lang.com/documentation/file.SASS_REFERENCE.html) or going through a tutorial at [Tutorialspoint](https://www.tutorialspoint.com/sass/index.htm).

#### Q: How can I install Bootstrap through a CDN? Locally?  
Instead of downloading all of Bootstrap's source code or minified files, they offer a CDN option, which provides instant access to Bootstrap's styles without all of the work. In order to use Bootstrap's CDN, all you have to do is add this HTML code to the ```<head>``` of you website:  
```html
<!-- Latest compiled and minified CSS -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">

<!-- Optional theme -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap-theme.min.css" integrity="sha384-rHyoN1iRsVXV4nD0JutlnGaslCJuC7uwjduW9SVrLvRYooPp2bWYgmgJQIXwl/Sp" crossorigin="anonymous">

<!-- Latest compiled and minified JavaScript -->
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>
```

#### Q: Once Firebase is hosting my website, how do I make changes?
All you have to do is re-deploy the firebase app in the root directory with ```firebase deploy```.


