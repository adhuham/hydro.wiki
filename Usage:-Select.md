## Introduction
To create a select query, pass fields as arguments to `->select()` method. All fields are escaped by default (ie. backticks added)
```php
$hydro->table('post')->select('id', 'title', 'content')->get();
// SELECT `id`, `title`, `content` FROM `post`
```

You can omit the `->select()`, in which case `*` will be default.
```php
$hydro->table('post')->get();
// SELECT * FROM `post`
```
## Aliasing
You can alias the fields by using `as` keyword.
```php
$hydro->table('post')->select('id as post_id', 'title as post_title', 'content as post_content')->get();
// SELECT `id` as post_id, `title` as post_title, `content` as post_content FROM post
```

## Table Prefix
You can prefix the fields with the table name.
```php
$hydro->table('post')->select('post.id', 'post.title', 'post.content')->get();
// SELECT `post`.`id`, `post`.`title`, `post`.`content` FROM `post`
```
Usage with field alias.
```php
$hydro->table('post')->select('post.id as post_id', 'post.title as post_title', 'post.content as post_content')->get();
// SELECT `post`.`id` as post_id, `post`.`title` as post_title, `post`.`content` as post_content FROM `post`
```

## MySQL Functions
MySQL Functions can be used by simply enclosing them in the fields. Escaping will be turned off in fields that contains a function.
```php
$hydro->table('post')->select('YEAR(published_date)', 'title')->get();
// SELECT YEAR(published_date), `title` FROM `post`
```
With field alias.
```php
$hydro->table('post')->select('COUNT(id) as total', 'content')->get();
// SELECT COUNT(id) as total, `content` FROM `post`
```

## Single Row
```php
$hydro->table('post')->select('id', 'title', 'content')->one();
```

## Multiple Row
```php
$hydro->table('post')->select('id', 'title', 'content')->get();
```
