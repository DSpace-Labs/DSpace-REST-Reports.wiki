## Enabling Sortable Report Tables with sortable.js

* Install http://www.kryogenix.org/code/browser/sorttable/
* Include sortable.js in index.html and query.html
```
    <!-- sortable.js can be obtained at http://www.kryogenix.org/code/browser/sorttable/ -->
    <script src="sorttable.js"></script>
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


