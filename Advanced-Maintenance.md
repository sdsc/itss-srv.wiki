##Table of Contents
* File structure
* What's in each file/what do I need to edit? 
* How do I add a new service? (New Row | Dropodwn menu)


###File structure
In order to properly edit and maintain this web tool, it is important to understand the file structure and which files should be edited. Below is a file tree of all significant files in the web tool. Files that are irrelevant or should not be edited are omitted.

```
itss-srv/
├── index.php
├── css/
│   └── global.css
├── images/
│   └── SDSCLogo.jpeg
├── js/
│   ├── begin.js
│   └── functions.js
└── tcpdf/
    └── pdf
        └── generatepdf.php


```
###What's in each file/what do I need to edit?
* **index.php** - displays the logo, the services on the left hand side of the screen, and the buttons for saving, loading, and generating an estimate. _Need to edit if you are changing prices or adding a new service._
* **css/global.css** - contains the style for the web tool. _May need to edit if you would like to change the color scheme or the way certain things look._
* **js/begin.js** - contains the code that is initialized at the very beginning. This includes code for the save/load buttons, initial subtotaling, and preventing automatic form submission when the Enter key is pressed. 
* **js/functions.js** - the meat of the web tool. This file handles adding services and calculating the estimated costs. _Need to edit this if you are changing prices or adding a new service._
* **tcpdf/pdf/generatepdf.php** - generates the PDF. Also in charge of creating the "contract" page after the estimates. _Edit this file to change the contract page._

###How do I add a new service?
Adding a new service is undoubtedly the most difficult part of this web tool. There are multiple files to edit, and there are so many different variations about the type of information each holds. The best way to navigate adding a new product would be to do it **carefully** and **methodically.** **Save a previous working version of the code before proceeding.**

**Step 1.**  
In the **index.php** file, find where all the service names, prices, and descriptions are listed. It should be at the top. Let's say, for example, we want to add a new service called Desktop Cleaning, for $15.00, and a description of "Organize all of your files and folders." You will need to add new values to each of these categories like so:  
```
<!-- NAMES OF ALL THE SERVICES -->
<?php
$NAME_STANDARD_VM = "Standard VM"; // existing service.
$NAME_DESKTOP_CLEANING = "Desktop Cleaning"; // ** we just added this. **
?>
<!-- PRICES OF ALL THE SERVICES -->
<?php
$PRICE_STANDARD_VM = 69.75; // existing service.
$PRICE_DESKTOP_CLEANING = 15.00; // ** we just added this. **
?>
<!-- TEXT ON HOVER DESCRIPTIONS FOR ALL SERVICES -->
<?php
$HOVER_STANDARD_VM = "1 vCPU, 2GB memory, 100 GB OS storage"; // existing service
$HOVER_DESKTOP_CLEANING = "Organize all of your files and folders." // ** we just added this. **
?>
```

**Step 2.**  
Locate within the **index.php** file the column with all the services are listed. There should be a comment above it that says `<!-- THIS IS THE COLUMN WITH ALL OF THE SERVICES LISTED ON THE LEFT HAND SIDE -->` Now underneath, there should be a lot of `<div>`'s and `<button>`'s. Slowly scroll down until you locate the comment `<!-- END OF COLUMN -->` You will be adding your code _IMMEDIATELY_ above this line.  
Copy and paste the following code:
```
<button class="add-button" title="Add Service" onclick="addProduct('SERVICE_CODE');">+</button>
<div class="services">
    <span class="service-name" title="<?php echo $HOVER_SERVICE_NAME ?>"> 
        <?php echo $NAME_SERVICE_NAME ?>
    </span>
    <span class="service-price">
        <?php echo "$" . number_format($PRICE_SERVICE_NAME, 2) ?>
    </span>
</div>
```

Now, in the `addProduct('SERVICE_CODE')` line, please replace `SERVICE_CODE` with a unique code for your service. In our previous example of Desktop Cleaning, maybe we can choose a unique code such as `DESK_CLEAN`. Remember this code. Also, **please remember to replace the $HOVER_SERVICE_NAME, $NAME_SERVICE_NAME,** and **$PRICE_SERVICE_NAME** with the appropriate variables. 

**Step 3.**  
In **js/functions.js**, we are finally going to be adding the table. At this time, we have to decide if this new service falls under an already existing category (VM, Storage, Consultation, Physical Administration, Cloud Compute?). If so, then when the new service is added to the estimate, it will be added under one of those categories. If not, then a new category has to be created.  

**Step 4.**
In **js/functions.js**, find all of these fields at the top of the file and add the price and the service name. 

**Step 5.**
Okay, now we are at the trickiest part. Scroll all the way down to the last product added in the addProduct() function. You should add your code immediately above the line that says `/* END ADDPRODUCT FUNCTION */`. Add the following code: 
```
else if (SERVICE_ID) {
}
```
Remember the SERVICE_ID we made up? 