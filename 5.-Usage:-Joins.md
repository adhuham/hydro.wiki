## Basic
Pass the name of the table to join with the foreign and primary key field names.
```php
$hydro->table('post')->leftJoin('tag', 'post.tag_id', '=', 'tag.id')->get();
// SELECT * FROM `post` LEFT JOIN `tag` ON (`post`.`tag_id` = `tag`.`id`)
```
```
->leftJoin(...)
->rightJoin(...)
->innerJoin(...)
```

## Alias
You can alias the joined table and the main table using `as` keyword.
```php
$hydro->table('post as p')->leftJoin('tag as t', 'p.tag_id', '=', 't.id')->get();
// SELECT * FROM `post` as p LEFT JOIN `tag` as t ON (`p`.`tag_id` = `t`.`id`)
```
Selecting fields from aliased joined and main table.
```php
$hydro->table('post as p')->select('p.title as title', 't.name as tag_name')->leftJoin('tag as t', 'p.tag_id', '=', 't.id')->get();
// SELECT `p`.`title` as title, `t`.`name` as tag_name FROM `post` as p LEFT JOIN `tag` as t ON (`p`.`tag_id` = `t`.`id`)
```

## Nested
Nested/Complex joins can be created by using `->having(...)` and `->orHaving(...)` which works similar to `->where(...)`
```php
$hydro->table('post')->leftJoin('tag', function ($q) {
    $q->having('post.tag_id', 'tag.id')->orHaving('tag.id', '>', 400);
})->get();
// SELECT * FROM `post` LEFT JOIN `tag` ON (`post`.`tag_id` = `tag`.`id` OR `tag`.`id` > 400)
```