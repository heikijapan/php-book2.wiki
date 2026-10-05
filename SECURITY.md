Learn about these things:

1. `Cross-Site Scripting (XSS)`
1. `SQL injection`

## Use TYPE CASTING

When taking in a value with `$_GET` then one step for hardening the system would be using type casting:

```php
$id = (int) $_GET['id'];

$stmt = $pdo->prepare("SELECT * FROM `notes` WHERE `id` < {$id}");

// Of course this is not going to stop all SQL attacks, but it will limit it. But aside of DB connections TYPE CASTING will harden the system a lot.
```