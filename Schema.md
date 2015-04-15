# Juju schema definitions

Juju schemas are JSON files with the following structure. Explanations follow.

    {
      "name": "schema_name",
      "namespace": "schema_namespace",
     ["baseClass": "jj_orm_BaseObject",]
     ["tablePrefix": null,]
      "tables":
      [
        {
          "name": "table_name",
         ["skipPhp": false,]
         ["skipSql": false,]
         ["phpName": null,]
         ["namespace": null,]
         ["baseClass": null,]
         ["readOnly": false,]
         ["description": null,]
          "columns":
          [
            {
              "name": "field_name",
              "type": "varchar|nvarchar|text|ntext|blob|int|bigint|decimal|float|double|datetime|boolean|object|objectSet",
             ["size": null,]
             ["scale": null,]
             ["phpName": null,]
             ["primaryKey": false,]
             ["required": false,]
             ["autoIncrement": false,]
             ["defaultValue": null,]
             ["lazyLoad": false,]
             ["description": null,]
             "objectType": "table_name",
             ["objectStorageColumns": ["<columnName>_<primaryKey1ColumnName>", "<columnName>_<primaryKey2ColumnName>", ...],]
             ["objectStorageTable": "_ref_<table1name>_<columnName>_<table2name>"]
            }, ...
          ]
        }, ...
      ]
    }

## Schema properties

* **name:** A unique identifier for the schema, e.g. `org.lkrms.juju.core`
* **namespace:** The default namespace for ORM objects, e.g. `jj.security`
* **baseClass:** Overrides the default base class for ORM objects. _(optional, default `jj_orm_BaseObject`)_
* **tablePrefix:** A prefix for table names, e.g. "core\_" _(optional, default `NULL`)_
* **tables:** An array of table objects.

### Table properties

* **name:** The table name, as it will appear in the database.
* **skipPhp:** If set, no ORM class will be generated for this table. _(optional, default `FALSE`)_
* **skipSql:** If set, no SQL will be generated for this table. _(optional, default `FALSE`)_
* **phpName:** Override the default ORM class name. _(optional, default is table name in CamelCase)_
* **namespace:** The namespace in which to create this table's ORM class. _(optional, default is to inherit schema namespace)_
* **baseClass:** Override the default base class for this table's ORM objects. _(optional, default is to inherit from schema baseClass)_
* **readOnly:** If set, no insert/update/delete methods will be available. _(optional, default `FALSE`)_
* **description:** A short description of the table. _(optional, default `NULL`)_
* **columns:** An array of column objects.

## Column properties

* **name:** The column name, as it will appear in the database.
* **type:** One of: `varchar`, `nvarchar`, `text`, `ntext`, `blob`, `int`, `bigint`, `decimal`, `float`, `double`, `datetime`, `boolean`, `object`, `objectSet`
* **size:** The length or precision (total number of digits) of the column. _(optional, default `NULL`)_
* **scale:** The scale (digits after the decimal point) of the column. _(optional, default `NULL`)_
* **phpName:** Override the default ORM class property name. _(optional, default is column name in CamelCase)_
* **primaryKey:** If set, this column will be added to the table's primary key. _(optional, default `FALSE`)_
* **required:** If set, this column will be NOT NULL. _(optional, default `FALSE`)_
* **autoIncrement:** If set, this column will be auto-incremented with each insert. _(optional, default `FALSE`)_
* **defaultValue:** The column's default value after calling `new Object`. _(optional, default `NULL`)_
* **lazyLoad:** If set, this column's data won't be loaded until it's requested. _(optional, default `FALSE`)_
* **description:** A short description of the column. _(optional, default `NULL`)_

### object and objectSet columns

To nest objects within others (i.e. to establish relationships between tables), use `object` and `objectSet` columns. An `object` column creates a one-to-one relationship with the designated type, while an `objectSet` column creates a one-to-many relationship.

Additional column properties for `object`s and `objectSet`s:

* **objectType:** Must match a defined table name.
* **objectStorageColumns:** By default, data for an `object` or `objectSet` is stored in one or more columns (one per primary key declared in the object type's definition) called `<columnName>_<primaryKey1ColumnName>[,<columnName>_<primaryKey2ColumnName>...]`. Override this here using an array of column names that matches the declared order of primary keys in the object type's definition. For an `objectSet`, the array must commence with column names that override primary key column names in THIS object's definition. _(optional, default `NULL`)_
* **objectStorageTable:** By default, data for an `objectSet` is stored in a table called `_ref_<table1name>_<columnName>_<table2name>`. Override this here. _(optional, default `NULL`)_