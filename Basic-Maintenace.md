## Table of Contents
* [Changing Prices](https://github.com/sdsc/itss-srv/wiki/Basic-Maintenace/#Changing_Prices)
* [Changing Names of Services](https://github.com/sdsc/itss-srv/wiki/Basic-Maintenace/#Changing_Names_of_Services)
* [Changing On-Hover Service Descriptions](https://github.com/sdsc/itss-srv/wiki/Basic-Maintenace/)
---

### Changing Prices
* **I want to change the prices/names of current services?** 

You should edit the **js/functions.js** and **index.php** files. 

In both the functions.js and index.php files, you will see all of the prices/names listed at the top with clear comments denoting where to edit. Simply edit these values and save to reflect the changes. 

_Note:_ For prices, please **do not** put them in between double quotes. For names, you **must** put them in between double quotes. 

_In functions.js:_

```
    var PRICE_SERVICE_NAME = 100.00; // what prices should look like.
    var NAME_SERVICE_NAME = "New Service Name"; // what service names should look like.
```

_In index.php:_

```
    $PRICE_SERVICE_NAME = 100.00; // what prices should look like.
    $NAME_SERVICE_NAME = "New Service Name"; // what service names should look like.
```

* **I want to change the on hover descriptions of the services?**

You should edit the **index.php** file.

The on hover descriptions are near the top of the file. Simply edit the description and save to see the changes.

```
    $HOVER_SERVICE_NAME = "This is a description of the service.";
```

* **I want to add a new service?** 

You should edit the **index.php** and **functions.js** files. 

Please refer to the [Adding a New Service](https://github.com/sdsc/itss-srv/wiki/Adding-a-New-Service) Wiki page to learn more.
