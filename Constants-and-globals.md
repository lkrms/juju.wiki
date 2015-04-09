Unless otherwise noted, the following constants and global arrays should be defined by your application before the Juju framework is loaded.

## Database connection settings

### JJ_DB_TYPE

Valid values include: `mysql`, `mssql`, `sqlite` or `pgsql`

### JJ_DB_HOST, JJ_DB_DATABASE, JJ_DB_USERNAME, JJ_DB_PASSWORD

Each of these should be self-explanatory.

### JJ_DB_PREFIX

You probably don't need this. If provided, the prefix will be added to the beginning of table names AFTER any schema-level prefixes are added.

## Miscellaneous settings

### $JJ_SCHEMAS = array()

This is a global array. Each element is expected to be an array with two elements:

- The full path to a JSON-encoded schema definition file.
- The connection ID or connection name for the target database (or `NULL` if using the default Juju database).

Registering a schema in this way will trigger the automatic creation (and maintenance) of database tables and ORM classes.

### JJ_DEFAULT_TIMEZONE

e.g. `Australia/Sydney`

See <http://php.net/manual/en/timezones.php>

