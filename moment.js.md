### Changing the locale

http://momentjs.com/docs/#/i18n/
    * change display language 
    * Change national convention (first day of week for example)

### Recipes 



http://momentjs.com/docs/#/get-set/day/
Monday is 1 Sunday is 6 
Previous week monday is -6 

....
* The previous monday from the 29/02/2016
````
$scope.moment('2016-02-29').day(1).toString(); 
````
* The monday one week before
````
$scope.moment('2016-02-29').day(-6).toString(); 
````