###**Table of Contents**

- [Types of Methods](#types)
- [Create Tables](#tables)
- [Edit Data](#edit-data)
- [Find Data](#find-data)
- [Pre-Built Find Methods](#pre-built)
- [Custom Find Methods](#custom-find)
- [Saving and Retrieving Data](#data-methods)
- [Additional Usage Notes](#usage-notes)

### <a name="types"></a> Types of Methods

There are four types of methods in this ORM. 

* **Statement Methods** may be chained. You must use one (and only one) starter per chain.
* **Caboose Methods** may be added to the end of statement chains that end with fetch. 
* **Query Methods** override statements and cabooses and may not be combined with anything other than save and fetch.
* **Data Methods** must be used to save or retrieve data. 

### <a name="tables"></a> Tables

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

Type: Query Method <br/>
Parameters: none

    _DROP TABLE table_

Deletes cascade.

### <a name="edit-data"></a> Editing Data

**SQL.Collection.insert**

Type: Query Method <br/>
Parameters: insertObj (field, value)

    _SQL: INSERT INTO table (fields) VALUES (values)_

**SQL.Collection.update**

Type: Statement Starter Method <br/>
Parameters: updateObj (field, value)

    _UPDATE table SET (fields) = (values)_

**SQL.Collection.remove**

Type: Statement Starter Method <br/>
Parameters: none

    _DELETE FROM table_

If not chained with where, will delete all rows in the table.

### <a name="find-data"></a> Finding Data 

#### <a name="pre-built"></a> Pre-Built Find Methods

**SQL.Collection.findOne**

Type: Query Method <br/>
Parameters: id (optional)

    _SELECT * FROM table WHERE table.id = id LIMIT 1; SELECT * FROM table LIMIT 1;_

If no parameters provided, will return one random result.

**SQL.Collection.first**

Type: Query Method <br/>
Parameters: limit (optional, default is 1)

    _SELECT * FROM table ORDER BY table.id ASC LIMIT 1;_

**SQL.Collection.last**

Type: Query Method <br/>
Parameters: limit (optional, default is 1)

    _SELECT * FROM table ORDER BY table.id DESC LIMIT 1;_

**SQL.Collection.take**

Type: Query Method <br/>
Parameters: limit (optional, default is 1)

    _SELECT * FROM table LIMIT 1;_

#### <a name="custom-find"></a>  Custom Find Methods

**SQL.Collection.select**

Type: Statement Starter Method <br/>
Parameters: fields (optional)

    _SELECT fields FROM table, SELECT * FROM table_

If no parameters provided, will return all fields.

**SQL.Collection.join**

Type: Statement Method <br/>
Parameters: join type, fields (array), join table

    _JOIN TYPE joinTable ON field = field_

**SQL.Collection.where**

Type: Statement Method <br/>
Parameters: command string (with ?'s for values), values as separate arguments

    _WHERE field operator comparator, WHERE field1 operator1 comparator1 AND/OR field2 operator2 comparator2_

**SQL.Collection.order**

Type: Caboose Method <br/>
Parameters: fields (can include DESC at end of string, defaults to ASC)

    _ORDER BY fields_

**SQL.Collection.limit**

Type: Caboose Method <br/>
Parameters: limit 

    _LIMIT 1_

**SQL.Collection.offset**

Type: Caboose Method <br/>
Parameters: offset

    _OFFSET 10_

**SQL.Collection.group**

Type: Caboose Method <br/>
Parameters: fields 

    _GROUP BY fields_

### <a name="data-methods"></a> Saving and Retrieving Data

All collection methods must be completed with save or fetch. Save makes changes to the database only. Fetch returns data.

### <a name="usage-notes"></a> **Additional Notes on SQL**

* Alter table is not available as you cannot alter tables after data has been inserted. Drop the table and recreate it. 
* Underscores are not permitted in table or field names. 