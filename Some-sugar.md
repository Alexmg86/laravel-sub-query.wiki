## Why is this needed?

Just so as not to write too much 😤

## Usage

### like

```php
// select * from `invoices` where `name` like '%foo%'
Invoice::like('name', 'foo')->get();
// select * from `invoices` where `name` like '%foo'
Invoice::likeLeft('name', 'foo')->get();
// select * from `invoices` where `name` like 'foo%'
Invoice::likeRight('name', 'foo')->get();
```

### casting

Imagine that you have a field in the database in the format of a string, and you need to sort by it like number. Of course you will cast it.   
Some types for example: date, datetime, time, char, signed, unsigned, binary.

```php
Invoice::castColumn('name', 'signed')->orderBy('name')->get();
```
or multiple
```php
Invoice::castColumn(['name' => 'signed', 'name2' => 'signed'])->orderBy('name')->get();
```
### force index

If you have indexes on the table, then you can use force index.

```php
Invoice::forceIndex('name')->orderBy('name')->get();
```