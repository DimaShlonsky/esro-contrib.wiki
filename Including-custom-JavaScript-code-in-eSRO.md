#Adding custom script to eSRO
There are several ways to include custom script in eSRO. 

For small ad-hoc JS customizations, you can append it to custom/style.js file. It is recommended that you add a condition to make you script run only on the relevant interfaces and/or pages, for example:

    if($("body").is(".interface-1505.screen-RecommendedShows_aspx")){
       console.log('custom stuff!');
    }

For larger customizations it is recommended to put the code in a separate file as an AMD module and load it using requireJs. For example:

custom/myCustomization1.js:

    define(['jquery'], function($){
        console.log('custom stuff!');
    });

custom/style.js:

    if($("body").is(".interface-1505.screen-RecommendedShows_aspx")){
        require(['custom/myCustomization1']);
    }

It is not required for customizations to define an AMD module, but it is recommended. More advanced customizations can provide actual modules to allow using them with arguments. For example:

custom/myCustomization2.js:

    define(['jquery'], function($){
        return (function(element){
            //do stuff on $(element);
        });
    });

custom/style.js:

    if($("body").is(".interface-1505.screen-RecommendedShows_aspx")){
        require(['custom/myCustomization2'], function(customizationFunc){
             customizationFunc(".someClass");
        });
    }

Finally, if you have many customizations and want to better organize them, you can do so by putting them in a folder and reference that folder in the Stylesheets field of the Interface settings. eSRO will look for files named after the current page and load them automatically. For example you can add `"~/custom/myCustomizations"` to the Stylesheets (aka CSS Files) of interface 1505 and have this file loaded automatically on page RecommendedShows.aspx:

custom/myCustomizations/RecommendedShows.aspx.js:

    require(['jquery'], function($){
        //do stuff on $(".someClass") or something;
    });

*Note* that for the above method to work, `custom/myCustomizations/RecommendedShows.aspx.js` has to exist as well, even if it's only an empty file

You can also hotlink a specific version of a file directly from this repository, via <http://rawgit.com>, for example:

https://rawgit.com/DimaShlonsky/esro-contrib/e34aafd5a804ec161cc6afda83ef974a8eb0b5fc/src/js/ItemExtraDataDlg-AutoClear.js

When testing you can also link to the latest version, but **BE WARNED!** This method must not be used in production, as rawgit does not allow it and it will block and blacklist the referring site if it causes exessive traffic.

https://rawgit.com/DimaShlonsky/esro-contrib/master/src/js/ItemExtraDataDlg-AutoClear.js