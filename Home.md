### Assignment 4
## QNO 1... WHAT IS THE DATATYPES IN MYSQL?
In MySql, there are main three types....
****1. Numeric
****2. String 
****3.Date and time
##1. Numeric
## Types....    Description
* TINYINT....   A very small integer
* SMALLINT....  A small integer
* MEDIUMINT.... A medium-sized integer
* INT....       A standard integer
* BIGINT....    A large integer
* DECIMAL....   A fixed-point number
* FLOAT....     A single-precision floating point number
* DOUBLE....    A double-precision floating point number
* BIT....       A bit field


##2.String
##Types....     Description
* CHAR....       A fixed-length non-binary(character) string
* VARCHAR....    A variable-length non-binary string
* BINARY....     A fixed-length binary length
* VARBINARY....  A variable-length binary string
* TINYBLOB....   A very small blob(binary large object)
* BLOB....       A small blob
* MEDIUMBLOB.... A medium-sized BLOB
* LONGBLOB....   A large BLOB
* TINYTEXT....   A very small non-binary string
* TEXT....       A small non-binary string
* MEDIUMTEXT.... A medium-sized non-binary string
* LONGTEXT....   A large non-binary string
* ENUM....       An enumeration;each column value may be assigned one enumeration member
* SET....        A set; each column value may be assigned zero or more set members.


##3.Date and Time
##Types....      Description
* DATE....       A data value in 'CCYY-MM-DD' format
* TIME....       A time value in 'hh;mm;ss' format
* DATETIME....   A date and time value in 'ccyy-mm-dd hh;mm;ss format
* TIMESTAMP....  A timestamp value in 'CCYY-MM-DD hh;mm;ss format
* YEAR....       A year vlaue in CCYY or YY format 


##Special Data types
##Types....     Description
* GEOMETRY....   A special value of any type
* POINT....      A point (a pair of X Y coordinates)
* LINESTRING.... A curve (one or more point values)
* POLYGON....    A polygon
* MULTILINESTRING.... A collection of LINESTRING values
* MULTIPOINT.... A collection of point values
* MULTIPOLYGON.... A collection of POLYGON values


##QNO2; What is DML and DDL? and the difference between DML and DDL? 
##DDL
DDL is the abbreviation of Data Definition Language.It is used to create and modify the structure of database objects in database.it is also used to define the database structure or schema.Some Examples;
* CREATE.... to create objects in database
* ALTER.... alters the structure of database
* DROP... delete objects from the database
* TRUNCATE....remove all records from a table including all space allocated for the records are removed
* COMMENT.... add comments to data
* RENAME.... rename an object


## DML
DML is the abbreviation of data manipulation language.it is used to managing data in schema objects.Some eexamples are;
* SELECT.... retreive data from aa database
* INSERT.... insert data from a database
* UPDATE....updates existing data within a table
* DELETE.... delete all records from a table,the space for tables remain 
* MERGE....  upsert operation (insert or update)
* CALL.... call a PL/SQL or java subpage
* EXPLAIN PLAN.... explain access path to data
* LOCK TABLE.... control concurenncy  
