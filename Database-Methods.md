### Types of Methods

There are four types of methods in this ORM. 

* **Statement Methods** may be chained. You must use one (and only one) starter per chain.
* **Caboose Methods** may be added to the end of statement chains that end with fetch. 
* **Query Methods** override statements and cabooses and may not be combined with anything other than save and fetch.
* **Data Methods** must be used to save or retrieve data. 

### Tables

**SQL.Collection.createTable**

Type: Query Method
Parameters: tableObj (field, [data type, constraints])

_CREATE TABLE field data type constraint_

createtable is required for all SQL collections. Data types and constraints must be passed as keywords.

Data Types:
* $number -> integer
* $string -> varchar(255)
* $json -> json
* $datetime -> date
* $float -> decimal
* $seq -> serial
* $bool -> boolean

Table Constraints:  
* $unique -> unique
* $check -> check*
* $exclude -> exclude
* $notnull -> not null
* $default -> default*
* $primary -> primary key

*Check and default should be passed as objects inside the field-data type/constraint array. The key is $check or $default and the value would be the check or default value.

**SQL.Collection.dropTable**

Type: Query Method
Parameters: none

_DROP TABLE table_

Deletes cascade.

### Editing Data

**SQL.Collection.insert**

Type: Query Method
Parameters: insertObj (field, value)

_SQL: INSERT INTO table (fields) VALUES (values)_

**SQL.Collection.update**

Type: Statement Starter Method
Parameters: updateObj (field, value)

_UPDATE table SET (fields) = (values)_

### Finding Data 



### Saving and Retrieving Data

All collection methods must be completed with save or fetch. Save makes changes to the database only. Fetch returns data.

**Additional Notes on SQL**

Alter table is not available as you cannot alter tables after data has been inserted. Drop the table and recreate it. 
