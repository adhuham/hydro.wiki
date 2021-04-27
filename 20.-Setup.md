Import `Hydro\Hydro` class and instantiate with PDOConnector.
```php
use Hydro\Hydro;

$pdo = PDOConnection(...);
$hydro = new Hydro($pdo);
```

You can also configure how you want to execute the query after it is built. Just pass a handler function as a second parameter to the constructor.
```php
$hydro = new Hydro($pdo, function ($pdo, $query, $params, $type) {
    $prepare = $pdo->prepare($query);
    $query = $pdo->execute($params);

    if ($type == Hydro::QUERY_TYPE_EXECUTE) {
        return $query;
    }

    if ($type == Hydro::QUERY_TYPE_FETCH_MANY) {
        return $query->fetchAll(PDO::FETCH_ASSOC);
    } elseif ($type == Hydro::QUERY_TYPE_FETCH_ONE) {
        return $query->fetch(PDO::FETCH_ASSOC);
    }
});
```

Query types:
```php
Hydro::QUERY_TYPE_EXECUTE
Hydro::QUERY_TYPE_FETCH_MANY
Hydro::QUERY_TYPE_FETCH_ONE
```