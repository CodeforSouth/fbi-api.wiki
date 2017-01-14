# Florida Restaurant Inspections API (FRIA)

It's an API that provides Florida Restaurant Inspections. 

## Endpoints

### [GET] / - discover all API endpoints

### [GET] /counties - display all counties

Example: http://45.55.191.140/counties

As of August, 2016, Miami-Dade and Monroe County has a `district` value of `D1` while Broward and West Palm Beach has a `district` value of `D2`.

Conties with numbers:
* Miami-Dade (listed as `Dade`): 23
* Monroe: 54
* Broward: 16
* Palm Beach: 60

### [GET] /businesses - list all businesses

### [GET] /inspections?businessName=*MCDONALD'S*

_You can use \* as wildcard in the name field._

### [GET] /inspections?zipCodes=33127 - Select by Location Zip Codes

You may also mix all query parameters for inspections:

http://45.55.191.140/inspections?zipCodes=33127,33314?startDate=2016-07-01&endDate=2016-07-10

Discover all possible query parameters by calling /inspections

Separate multiple zip codes with a comma

### [GET] /inspections/:id - Full detailed inspection info for the given Inspection Id

http://45.55.191.140/inspections/5888722

Check the Violation Codes:

### [GET] /violations

Or navigate to
http://www.myfloridalicense.com/dbpr/sto/file_download/layout/public-records-hr.html
Go to the table **Food Service Violations Numbered 1-58**, and check extractions after 2013._

Pagination and filtering inspections by startDate and endDate available.

Also see the following descriptions:
* http://www.myfloridalicense.com/dbpr/hr/inspections/FoodHighPriority.html
* http://www.myfloridalicense.com/dbpr/hr/inspections/FoodIntermediate.html
* http://www.myfloridalicense.com/dbpr/hr/inspections/FoodBasic.html
