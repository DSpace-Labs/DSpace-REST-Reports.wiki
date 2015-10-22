## Using this code with DSpace5
* Install https://github.com/DSpace/DSpace/pull/1062
* Add the following code into restCollReport.js and restQuery.js
* Change the following to pull the correct id for each DSpace Object

```
var CollReport = function() {
	Report.call(this);
```
TO
```
var CollReport = function() {
	Report.call(this);
	this.getId = function(obj) {return obj.id;}
```

