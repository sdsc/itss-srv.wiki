## Table of Contents
* File Structure
* File Descriptions
* Function Descriptions
* Use Cases for Testing functionality
* Naming Conventions for id, class, and indexing



### File structure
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
        └── saveForm.php
        └── loadForm.php
        └── clearForm.php
        └── getForms.php




```
### File Descriptions
* **index.php** - displays the logo, the services on the left hand side of the screen, and the buttons for saving, loading, and generating an estimate. _Need to edit if you are changing prices or adding a new service._
* **css/global.css** - contains the style for the web tool. _May need to edit if you would like to change the color scheme or the way certain things look._
* **js/begin.js** - contains the code that is initialized at the very beginning. This includes code for the save/load buttons, initial subtotaling, and preventing automatic form submission when the Enter key is pressed. 
* **js/functions.js** - contains all the price constants, row constants, and functions used for calculating the estimated costs for different use cases. _Need to edit this if you are changing prices or adding a new service._
* **js/addproduct.js** - handles adding services and calculating the estimated costs. _Need to edit this if you are changing prices or adding a new service._
* **tcpdf/pdf/generatepdf.php** - generates the PDF. Also in charge of creating the "contract" page after the estimates. _Edit this file to change the contract page._
* **tcpdf/pdf/generateestimate.php** - generates the estimate. Same as generatepdf.php except doesn't include the Exhibit A.
* **tcpdf/pdf/saveForm.php** - Allows the user to enter save a custom Form with a user specified name. The form is saved to a file.
* **tcpdf/pdf/loadForm.php** - Allows the user to load a previously saved form through a dropdown menu.
* **tcpdf/pdf/clearForm.php** - Allows the user to remove any previously stored saved forms.
* **tcpdf/pdf/getForms.php** - retrieves the saved forms to populate the dropdown menus. 
 
### Function Descriptions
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
* **headerInfo** - This function allows user input for Customer name and author for the generated Estimate PDF
 * id - the identifier of the Created by or Created for input box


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
**addProduct - This function adds a product to the table. The rows are different
                depending on the product.
 * id - type of product being added
 * Description: This function adds a product to the table. The rows are different
                depending on the product.

### Use Cases for Testing Functionality
It is important to check for the main user cases, and every combination of the cases below. 

* User adds a product and enters in quantity values in the text fields.
* User adds a product, changes Affiliation, then enters quantity values.
* User adds a product, enters values, changes units
* User adds a product, changes Affiliation, enters values, changes units.
etc.

### Naming Conventions for id, class, and indexing

Below is the naming rules for items within each service. Refer to the function addLineItem to see how it is used and how you should call to this function to add items in addProduct.

**lineitem.id = id_prefix + "-price/qty/sub" + vm_num + (++item_num);**
example for Base Item in Standard VM: id="st-vm-price11"

* The id_prefix refers to the type of service it is, for example "hs-vm" or "pa" for physical administration.
* The second string is either "-price" or "-qty" or "-sub". It is important to note that this refers to different columns with a single line item. 
* vm_num refers to which service was just added. This is an index that is incremented every time addProduct is called. For example, if Standard VM and High Security VM services were added in this specific order, then the vm_nums are 1 and 2 respectfully.
* item_num refers to which item in the grid. This is an index that is incremented for each line item. Increment this every time you pass item_num to addLineItem.

