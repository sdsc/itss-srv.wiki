## Table of Contents
* [Changing Prices](https://github.com/sdsc/itss-srv/wiki/Basic-Maintenace#changing-prices)
* [Changing Names of Services](https://github.com/sdsc/itss-srv/wiki/Basic-Maintenace#changing-names-of-services)
* [Changing On-Hover Service Descriptions](https://github.com/sdsc/itss-srv/wiki/Basic-Maintenace#changing-on-hover-service-descriptions)


### Changing Prices
You will need to edit the **js/functions.js** and **index.php** files. 

In both the functions.js and index.php files, you will see all of the prices listed at the top with clear comments denoting where to edit. Simply edit these values and save to reflect the changes. 

_In functions.js:_

```
    var PRICE_SERVICE_NAME = 100.00; // what prices should look like.
```

_In index.php:_

```
    $PRICE_SERVICE_NAME = 100.00; // what prices should look like.
```

### Changing Names of Services

You will need to edit the **js/functions.js** and **index.php** files. 

In both the functions.js and index.php files, you will see all of the names of the services listed at the top with clear comments denoting where to edit. Simply edit these values and save to reflect the changes. 

**Important Note:** Service names _must_ be enclosed by double quotes. 

_In functions.js:_

```
    var NAME_SERVICE_NAME = "New Service Name"; // what service names should look like.
```

_In index.php:_

```
    $NAME_SERVICE_NAME = "New Service Name"; // what service names should look like.
```

### Changing On-Hover Service Descriptions

You will need to edit the **index.php** file. 

In the index.php file, you will see all of the on-hover descriptions listed at the top with clear comments denoting where to edit. Simply edit these values and save to reflect the changes. 

**Important Note:** Descriptions _must_ be enclosed by double quotes. 

_In index.php:_

```
    $HOVER_SERVICE_NAME = "This is a short description of the service."; // what descriptions should look like.
```