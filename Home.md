# Florida Restaurant Inspections API (FRIA)

API that provides Florida Restaurant Inspections Records 

API use documentation at: http://codefor.miami/restaurant-inspections-api

Miami-Dade and Monroe County has a `district` value of `D1` while Broward and West Palm Beach has a `district` value of `D2`.

Counties with numbers:
* Miami-Dade (listed as `Dade`): 23
* Monroe: 54
* Broward: 16
* Palm Beach: 60


### [GET] /inspections?businessName=*MCDONALD'S*
_You can use \* as wildcard in the name field._


Check the Violation Codes:

### [GET] /violations

Or navigate to
http://www.myfloridalicense.com/dbpr/sto/file_download/layout/public-records-hr.html
Go to the table **Food Service Violations Numbered 1-58**, and check extractions after 2013._

Also see the following violation descriptions:
* http://www.myfloridalicense.com/dbpr/hr/inspections/FoodHighPriority.html
* http://www.myfloridalicense.com/dbpr/hr/inspections/FoodIntermediate.html
* http://www.myfloridalicense.com/dbpr/hr/inspections/FoodBasic.html
