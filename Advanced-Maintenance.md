##Table of Contents
* Structure of the files

####Structure of the files
In order to better maintain the web tool, it is very important to understand the structure of the files so that you may one day create another product to add to the table. 

The structure of the files looks a little something like this: 
```
    index.php
    /css
    ... global.css
    /js
      ... begin.js
      ... functions.js
     /images
...              various image files
```

The first file, index.php, takes care of displaying the initial products and the logo of the page. 

If you ever wanted to change the style of the page, go into the css folder and edit the globals.css file. 
Each of the products are wrapped in a div element, with the 

The js folder is where all of the js files are found. This is where all of the magic happens. Almost always, this file should be open for quick editing. This is the file that you should be editing if you need to change any prices or add any table rows. 

