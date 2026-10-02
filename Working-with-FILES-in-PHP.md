These are some useful functions to work with files:

## `opendir()`

 - this opens a FILE STREAM of a DIR. And is recommended to used with `closedir()` to close the stream and open resources. But PHP is very smart and it will close the stream and clean up automatically, but for clean code purposes try to use `opendir()` and `closedir` as a pair.

- it is usually used with `$handle` variable which is the OPEN STREAM that this function creates, like this `$handle = opendir(__DIR__ . '/images');`

## `closedir()`

- this is an opposite to `opendir()` function which closes FILE STREAM. It should be used with `opendir()` function.

## `readdir()`

- this is a very helpful function which reads files inside a DIR one by one and **remembers** the last file it went through. Usually used together with `WHILE` loop.

## `scandir()`

- it scans the directory and gives back files as an array