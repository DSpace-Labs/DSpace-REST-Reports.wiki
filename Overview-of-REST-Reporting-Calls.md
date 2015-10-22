# GET /rest 
Ask the REST API for report-related requests
* GET /reports - Return a list of report tools built on the rest api
* GET /reports/{nickname} - Return a redirect to a specific report
* GET /filters - Return a list of use case filters available for quality control reporting
* GET /filtered-collections - Return collections and item counts based on pre-defined filters
* GET /filtered-collections/{collection_id} - Return items and item counts for a collection based on pre-defined filters
* GET /filtered-items - Retrieve a set of items based on a metadata query and a set of filters

# GET /rest/reports
Ask the REST API for available reports.  These have been configured in rest.cfg.
![image](https://cloud.githubusercontent.com/assets/1111057/9948911/5ea377d6-5d5c-11e5-9835-145a5da80f8e.png)

# GET /rest/reports/[report name]
This will re-direct to the configured report

# GET /rest/filters
Ask the REST API for available filters.  These have been configured in rest.cfg.
![image](https://cloud.githubusercontent.com/assets/1111057/9948931/980dd976-5d5c-11e5-8f79-66b754a4ed7d.png)
