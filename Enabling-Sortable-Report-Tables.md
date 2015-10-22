## Enabling Sortable Report Tables with sortable.js

* Install sortable.js http://www.kryogenix.org/code/browser/sorttable/ 
* Add to /dspace/modules/xmlui/src/main/webapp/static/rest-aux
* Include sortable.js in index.html and query.html

CHANGE
```
   <!-- <script src="../rest-aux/sorttable.js"></script> -->
```
TO
```
   <script src="../rest-aux/sorttable.js"></script>
```


* Enable sortable in the report code in restCollReport.js and restQueryReport.js

CHANGE
```
var CollReport = function() {
	Report.call(this);
	//If sortable.js is included, uncomment the following
	//this.hasSorttable = function(){return true;}

var QueryReport = function() {
	Report.call(this);
	//If sortable.js is included, uncomment the following
	//this.hasSorttable = function(){return true;}

```
TO
```
var CollReport = function() {
	Report.call(this);
	//If sortable.js is included, uncomment the following
	this.hasSorttable = function(){return true;}

var QueryReport = function() {
	Report.call(this);
	//If sortable.js is included, uncomment the following
	this.hasSorttable = function(){return true;}
```


