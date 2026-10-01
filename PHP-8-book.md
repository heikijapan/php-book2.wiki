“I love coding. But coding isn't the thing I moved to Okinawa to do.”

## Control-Flow Keywords

These help control code execution flow: **BREAK**, **CONTINUE**, , **RETURN**, **GOTO**, **EXIT** and **DIE**.

**BREAK** -> breaks out from loops (eg foreach) by one level

**CONTINUE** -> if certain condition has been met then code will skip it

**RETURN** -> saves output of a function and then returns the value when ECHOED. RETURN also can the FLOW back to the main code flow

**GOTO** -> it 'flies' directly to the code where you have used named labels. It is a valid command in PHP but it makes code hard to follow therefore it's usages is discouraged.

**EXIT** and **DIE** -> they do the same thing **Stops the script immediately**. It can take strings as message `die('No connection to DB');` therefor it can be used for debugging (cos script will stop there and the message gives you good info), but the message can also be info you want to display to users.

## LOOPS

There are three types of LOOPS in PHP: FOR, FOREACH and WHILE loop.

### FOREACH loop

Is the most commonly used loop and it is used heavily when working with ARRAYS and data structures.

```php
<?php foreach ($names as $name) {
echo $name;
?>
```

### FOR loop

Use this type of loop when you know beforehand how many times the loop should run.

```php
<?php for($i; $i <= 10; $i++) {
echo $i;
?>
```

```



