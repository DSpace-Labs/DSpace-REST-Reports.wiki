## Using this code with DSpace5
* Install https://github.com/DSpace/DSpace/pull/1062
* This code also exists at https://github.com/Georgetown-University-Libraries/DSpace/tree/rest-reports-for-5_x
* Add the following code into restCollReport.js and restQuery.js to pull the correct id for each DSpace Object

```
var CollReport = function() {
	Report.call(this);

var QueryReport = function() {
	Report.call(this);
```
TO
```
var CollReport = function() {
	Report.call(this);
	this.getId = function(obj) {return obj.id;}

var QueryReport = function() {
	Report.call(this);
	this.getId = function(obj) {return obj.id;}

```

