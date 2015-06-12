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
At this time, we have to decide if this new service falls under an already existing category (VM, Storage, Consultation, Physical Administration, Cloud Compute?). If it does, then continue on to Step 4. If not, then go down further in the code until you see `<!-- START QUOTE-CONTENT. CONTAINS ALL TABLES -->`. Scroll down some more until you see `<!-- END QUOTE-TABLE. ADD NEW TABLES ABOVE THIS LINE -->`. Add the following code above this line:  
```
<table class="tables" id="****unique-table****" colspan="5" cellspacing="0" style="font-size: 11px">
    <tr style="font-size: 11px; background-color: #ccc; font-weight: bold;">
        <td colspan="1" width="20">&nbsp;</td>
            <td colspan="1" width="170">
                <?php echo $NAME_SERVICE_NAME ?>
            </td>
        <td colspan="1" width="152">
            &nbsp;
        </td>
        <td colspan="1" width="63">
            &nbsp;
        </td>
        <td colspan="1" width="135">
            &nbsp;
        </td>
    </tr>
</table>
<table class="total-table" id="****unique-table-totals****" colspan="5" width="810">
    <tr>
        <td colspan="4" width="405" height="40" valign="bottom">
            <b><?php echo $NAME_SERVICE_NAME ?> Total: </b>
        </td>
        <td colspan="1" width="135">
            <input type="text" id="****unique-table-sub-total****" name="****unique-table-sub-total****" size="20" value="$0.00" readonly>
        </td>
    </tr>
</table>
```  
Remember to replace the $NAME_SERVICE_NAME with the appropriate variable names. (There are two)  
ALSO, **VERY IMPORTANT**, please replace the ****unique-table**** with a unique table name. This unique table name **MUST** end in -table. An example of what these names should look like:

| **unique-table** | **unique-table-totals** | **unique-table-sub-total** |
| ---------------- | ----------------------- | -------------------------- |
| desk-clean-table | desk-clean-table-totals | desk-clean-table-sub-total |
| cl-compute-table | cl-compute-table-totals | cl-compute-table-sub-total |
| vm-table         | vm-table-totals         | vm-table-sub-total         |

**Step 4.**
In **js/functions.js**, find the prices at the top of the file. Add the new service's price to these lists. It should look similar to when we added prices in the index.php file except the syntax is a little bit different. 

`var PRICE_SERVICE_NAME = 99.99; // syntax for adding new price`

**Step 5.**  
In **js/functions.js**, we are finally going to be adding the table. If you added a new table for a new category in Step 3, then refer to Example A. If you did not, then refer to Example B.

Locate the switch-case statement in the beginning of the addProduct() function in **js/functions.js**. It looks like this:

```
switch (id) {
    case 'ST_VM':
    case 'HS_VM':
        ..
        break;
}
```

_Example A - New category_

If the new service does not belong to an existing category, then add a new case like so:  
```
/* Desktop Cleaning Table */
case 'DESK_CLEAN':
    var table = document.getElementById('****unique-id-table****);
    var totals = document.getElementById('****unique-id-totals***');
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
```

_Example B - Existing category_

If the new service belongs to an existing category, like Physical Administration for example, then we will add it like so: 
```
/* Physical Administration Table */
case 'SYS_MAN':
case 'DESK_CLEAN':
    var table = document.getElementById('pa-table');
    var totals = document.getElementById('pa-table-totals');
    break;
```  

_What's the difference between the two?_ The difference between Exhibit A and Exhibit B is the stacking of the cases. As you can see in Exhibit A, which is a completely new category, it is a standalone case. In Exhibit B, which belongs to an existing category, we appended it to an existing case; therefore, it shares the same table name as the existing category. This makes sense because we did not create a new table for the existing category.

**Step 5.**
Okay, now we are at the trickiest part. Scroll all the way down to the last product added in the addProduct() function. You should add your code immediately above the line that says `/* END ADDPRODUCT FUNCTION */`. Add the following code: 
```
else if (SERVICE_ID) {
}
```
Remember the SERVICE_ID we made up? You are going to be putting in here. All of your code should go within these brackets. 

**Step 6.**  
So every single product in this estimator has the same basic structure and it looks like this:  

| (Remove Button) | Name of Service | Description Box |
| --------------- | --------------- | --------------- |

| Options |
| ------- |

| Specifications |
| -------------- | 

| Item | Price | Qty | Cost |
| ---- | ----- | --- | ---- |

We are going to try to recreate this. With our specific 