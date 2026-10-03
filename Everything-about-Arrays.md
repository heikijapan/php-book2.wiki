- The more you learn and master arrays the better and dynamic your apps will be.
- Arrays are very good for data analyses as well.

## Useful and often used array functions

### `array_values`

This generates new array from array that has some unset values.

```php
$cars = ['Toyota', 'Honda', 'Suzuki', 'Nissan'];

unset($cars[0); // extracts key[0] and it's value, but other keys and values do not shift towards position [0]

$new_array = array_values($cars) // This array has been regenerated and has key[0]

```