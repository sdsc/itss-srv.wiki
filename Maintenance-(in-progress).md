##Table of Contents
* File Structure
* File Descriptions
* Function Descriptions
* Use Cases for Testing functionality
* Naming Conventions for id, class, and indexing
* How to Add New Service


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
|   └── addproduct.js
└── tcpdf/
    └── pdf
        └── generatepdf.php
        └── generateestimate.php


```
###File Descriptions
* **index.php** - displays the logo, the services on the left hand side of the screen, and the buttons for saving, loading, and generating an estimate. _Need to edit if you are changing prices or adding a new service._
* **css/global.css** - contains the style for the web tool. _May need to edit if you would like to change the color scheme or the way certain things look._
* **js/begin.js** - contains the code that is initialized at the very beginning. This includes code for the save/load buttons, initial subtotaling, and preventing automatic form submission when the Enter key is pressed. 
* **js/functions.js** - contains all the price constants, row constants, and functions used for calculating the estimated costs for different use cases. _Need to edit this if you are changing prices or adding a new service._
* **js/addproduct.js** - handles adding services and calculating the estimated costs. _Need to edit this if you are changing prices or adding a new service._
* **tcpdf/pdf/generatepdf.php** - generates the PDF. Also in charge of creating the "contract" page after the estimates. _Edit this file to change the contract page._
* **tcpdf/pdf/generateestimate.php** - generates the estimate. Same as generatepdf.php except doesn't include the Exhibit A.

###Function Descriptions
Below are the descriptions for the important functions used specifically for adding products and estimation functionalities. 
**js/functions.js**
* **changePrices** - This function changes the prices of the services when the user changes affiliation (UC or External).
 * affiliation - either UC or external to change specific pricings
   price - array of prices per flavor/item
* **getEstimate** - This function calculates the subtotals within one line item and populates the subtotal column at the farthest right. 
 * type - the type of field (used in the function validate())
 * id - the id of the field
 * price - price of the product
 * dest - the id of the destination (furthest right cell/ subtotal) to output the result
 * category - which category this belongs to
* **sub** - takes all elements with specified theclass name and then outputs it to a destination. theclass is either "sub" or theclass prefix (i.e. "vm-sub"). "sub" is used to subtotal within the service (all the totals in the right column) and outputs the result by the label "Monthly Total", else if theclass contains the service prefix, the result is outputted to the "Subtotal:" row located at the bottom of the item lines and is added to the category subtotal above the "Monthly Total" row (i.e. VM Services Total).
 * theclass - the name of the class with all values to be subtotaled, with the formula theclass + '-total'
* **validate** - Called by getEstimate. Checks if user input is valid, or within range for that specific item. Will print error message or correct result, depending on true/false
 * type - type of field to validate
 * id - id of field to validate
 * dest - where to output error message or result
* **removeProduct** - Deletes a product and its associated rows and recalculates subtotals by calling sub.
 * rowNum - the index of the row to delete
 * deleteNum - the number of rows to delete
 * category - the category of the service
* **changeUnits** - toggles the TB or GB units and changes the prices accordingly, calls getEstimate to do the recalculating after the prices are adjusted to the right units
 * vm_qty - the id prefix used for the 2nd cell/ quantity cell
 * id - the entire id used to set the value
 * item_num - the item_num
 * category - category passed to getEstimate
**js/addproduct.js** 
* **addTitleOptions** - This is a helper function for addProduct which will generate the title, description box,
    option rows (affiliation and/or OS), and the two specifications rows (one with just "Specifications" 
    and the other with Item/Price/Qty/Cost as cells)
 * table - the table
 * title - the header title for the service
 * rowsString - the string used to id the row for removeProduct
 * category - the category used for removeProduct
**addItemLine - This is a helper function for addProduct which will generate one single line for the item nam, price, qty fields, and subtotal/cost. 
 * table - the table
 * item_name - Item name as a string
 * price - Price as a decimal, without prefixes and suffixes
 * id - The prefix used for all id's
 * vm_num - the number assigned to the entire service
 * item_num - the number assigned to the item within the service
 * tooltip - Tooltip for the input field for qty as a String
 * typeEstimate - Type which is used for populating getEstimate parameters
 * category - Units suffix for price as a string, including the "/"
 * unit_per_price - Unit (static) displayed next to price
 * default_unit - Unit (static) displayed next to input field in qty 
 * TB_GB - boolean for displaying the dropdown menu next to qty to change units (TB and GB)
**addProduct** - This function adds a product to the table. The rows are different
                depending on the product.
 * id - type of product being added
 * Description: This function adds a product to the table. The rows are different
                depending on the product.

###Use Cases for Testing Functionality
It is important to check for the main user cases, and every combination of the cases below. 

* User adds a product and enters in quantity values in the text fields.
* User adds a product, changes Affiliation, then enters quantity values.
* User adds a product, enters values, changes units
* User adds a product, changes Affiliation, enters values, changes units.
etc.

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

| (Empty Cell) | Options |
| ------------ | ------- |

| (Empty Cell) | Specifications |
| ------------ | -------------- | 

| (Empty Cell) | Item | Price | Qty | Cost |
| ------------ | ---- | ----- | --- | ---- |

Notice that in the 0th column, there is always an empty cell. This is because we have taken up column space for a Remove button, but we only ever have one remove button. So for the rest of the table besides the remove button, there is an empty cell. We will talk more about this later. 

### Template for adding a new service
```
var row = table.insertRow(rowCount);

var cell = row.insertCell(0);
var remove = document.createElement("button");
remove.appendChild(document.createTextNode("-"));
cell.appendChild(remove);
cell.setAttribute("colspan", "1");
remove.className = "remove-button";
remove.setAttribute("value", "-");
remove.setAttribute("rownumber", "row" + service_num);
remove.setAttribute("title", "Remove Service");
remove.setAttribute("onclick", "removeProduct(this.getAttribute('rownumber'), ROWS_SERVICE_NAME, 'SERVICE_ID')");

var cell = row1.insertCell(1);
cell.appendChild(document.createTextNode(NAME_SERVICE_NAME));
cell.setAttribute("colspan", "1");
cell.className = "service-title";

cell = row.insertCell(2);
var description_box = document.createElement("textarea");
description_box.setAttribute("colspan", "3");
description_box.id = "description" + service_num;
description_box.setAttribute("num", service_num);
description_box.setAttribute("name", " ");
description_box.setAttribute("onchange", "changeDescription(this.getAttribute('num'), this.value)");
description_box.setAttribute("rows", "5");
description_box.setAttribute("cols", "30");
cell.appendChild(description_box);
document.getElementById("description" + service_num).innerHTML = "Enter a description here";
cell.setAttribute("colspan", "2");

/* This row is for options... if there are no options, do not include this... delete up until the comment that tells you to stop deleting */
var row = table.insertRow(++rowCount);
var cell = row.insertCell(0);
cell.setAttribute("colspan", "1");

var cell = row.insertCell(1);
cell.setAttribute("style", "font-weight: bold");
cell.appendChild(document.createTextNode("Options"));
cell.setAttribute("colspan", "1");

var row = table.insertRow(++rowCount);
var cell = row.insertCell(0);
cell.setAttribute("colspan", "1");

var cell = row.insertCell(1);
cell.appendChild(document.createTextNode("\u00a0\u00a0\u00a0\u00a0Sample Option:"));

/* uncomment this code if you want a dropdown menu
var cell = row.insertCell(2);
var dropdown = document.createEelment("select");
dropdown.id = "dropdown" + service_num;
dropdown.setAttribute("name", "dropdown" + service_num);
dropdown.setAttribute("value", "Default Option");
dropdown.setAttribute("title", "Description of your dropdown goes here");
dropdown.setAttribute("optionval", service_num);
dropdown.setAttribute("onchange", "changeValue(this.id, document.getElementById(this.id).value, service_num)");


// copy and paste the following 3 lines as many times as needed for all of your options.
option = new Option("Option 1", "Option 1", false, false);
option.id = "Option1" + service_num;
dropdown.appendChild(option);

cell.appendChild(dropdown);
cell.setAttribute("colspan", "2");

*/ // end of dropdown

/* Delete until here if the product does not have any options. */

// NOTE TO SELF ADD SPECIFICATIONS
```
#### How to create a row
So every table has rows, columns, and cells. First thing when we're building our table is to create a row. The first time we create a row, we must put in this code: 
```
var row = table.insertRow(rowCount);
```
We have already previously defined table and rowCount, so don't worry about that. Every subsequent time we create a row, we must put in this code: 
```
var row = table.insertRow(++rowCount);
```
Notice we are just incrementing the rowCount by one. This is necessary because we need to keep track of the number of rows there are in the table. 

#### How to create a cell
After we create a row, we would want to fill it with cells. To do this, we type in the following code: 
```
var cell = row.insertCell(0);
```
0 refers to the first column. Everything is 0-index based, so 0 = first, 1 = second... To make things easier, I will now refer to things as the 0th row, the 1st row, 2nd row, etc... Just remember that everything is 0 based!

As mentioned before, except for the remove button, the 0th column is always going to be empty. So, it would help to just copy and paste the following piece of code every time you create a new row.

#### How to create a text element
In some cells, we would like to just show text. For example, the name of the service, the "Options" header, or the "Specifications" header. Let's create the Options Header. 