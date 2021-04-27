## Basic
You can use the second argument to give a logical operator or you can pass only two arguments which will use `=` as a default logical operator.
```php
$hydro->table('post')->where('id', 1)->get();
// SELECT * FROM `post` WHERE `id` = ?
$hydro->table('post')->where('id', '<', 1)->get();
// SELECT * FROM `post` WHERE `id` < ?
```

You can chain the `->where(...)` to use `AND` operator.
```php
$hydro->table('post')->where('id', 1)->where('title', 'Untitled')->get();
// SELECT * FROM `post` WHERE `id` = ? AND title = ?
```

`OR` can be used the same way.
```php
$hydro->table('post')->where('id', 1)->orWhere('title', 'Untitled')->get();
// SELECT * FROM `post` WHERE `id` = ? OR title = ?
```

## Is Null / Is Not Null
```php
$hydro->table('post')->whereNull('id')->get();
// SELECT * FROM `post` WHERE `id` IS NULL
$hydro->table('post')->whereNotNull('id')->get();
// SELECT * FROM `post` WHERE `id` IS NOT NULL
```
```
->whereNull(...)
->whereNotNull(...)
->orWhereNull(...)
->orWhereNotNull(...)
```

## In / Not In
```php
$hydro->table('post')->whereIn('id', [1, 2, 3, 4, 5])->get();
// SELECT * FROM `post` WHERE `id` IN (?, ?, ?, ?, ?)
```
```
->whereIn(...)
->whereNotIn(...)
->orWhereIn(...)
->orWhereNotIn(...)
```

## Between / Not Between
```php
$hydro->table('post')->whereBetween('id', 10, 500)->get();
// SELECT * FROM `post` WHERE `id` BETWEEN ? AND ?
```
```
->whereBetween(...)
->whereNotBetween(...)
->orWhereBetween(...)
->orWhereNotBetween(...)
```

## Nested
Use closures to nest where.
```php
$hydro->table('post')->whereNotNull('id')->where(function ($q) {
    $q->whereIn('id', [1, 2, 3])->orWhere(function ($q) {
        $q->where('title', 'Untitled')->orWhereNotNull('content');
    });
})->get();
// SELECT * FROM post WHERE `id` IS NOT NULL AND (`id` IN (?, ?, ?) OR (`title` = ? OR `content` IS NOT NULL))
```

## MySQL Function
Same as with `->select(...)`, you can wrap the field around the function.
```php
$hydro->table('post')->where('YEAR(published_date)', 2020)->get();
// SELECT * FROM `post` WHERE YEAR(published_date) = ?
```