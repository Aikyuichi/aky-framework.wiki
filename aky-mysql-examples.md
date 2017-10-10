## Examples
* Connection
* Simple query
* Prepare statement

### Connection
```php

```

### Simple query.  
```php
$mysql = new aky_mysql_connection('db_name', 'server', 'user', 'password');
$mysql->open();
$result = $mysql->execute_single_query('SELECT person_id, name FROM person;');
$mysql->close();
```

### Prepare statement
```php

```