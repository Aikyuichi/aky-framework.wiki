## Examples
* [Connection](#Connection)
* [Simple query](#simple-query)
* [Prepare statements](#prepare-statements)

### Connection
```PHP
$mysql = new aky_mysql_connection('db_name', 'server', 'user', 'password');
```
You can define one or more of the parameters as constants, using the following names:   
```PHP
define('DB_SERVER', 'localhost');
define('DB_NAME', 'db_name');
define('DB_USER', 'user');
define('DB_PASSWORD', 'password');

$mysql = new aky_mysql_connection();
```

### Simple query
```PHP
$mysql = new aky_mysql_connection('db_name', 'server', 'user', 'password');
$mysql->open();
$result = $mysql->execute_single_query('SELECT person_id, name FROM person;');
$mysql->close();
```

### Prepare statements
To write (modify o delete) information to the database.
```PHP
$mysql = new aky_mysql_connection();
$query = 'INSERT INTO person(person_id, name) VALUES(?1, ?2)';
$statement = $mysql->prepare_statement($query);
$statement->bind_int_parameter(1, 2);
$statement->bind_string_parameter(2, 'Jhon');
$statement->execute();
$statement->close();
$mysql->close();
```

To retrieve information from the database.
```PHP
$mysql = new aky_mysql_connection();
$query = 'SELECT name FROM person WHERE person_id = ?1;';
$statement = $mysql->prepare_statement($query);
$statement->bind_int_parameter(1, 2);
$result = $statement->result_as_array();
$statement->close();
$mysql->close();
```