OK, time is a very deep topic and needs that you understand UNIX timestamp and UTC time.

## UNIX timestamp

This a POINT in time and is shown in seconds since 1970/1/1. This does not take into account calendar nor different time zones. It is useful when you have `$time_start` and `$time_end` and you want to know difference between START and END.

This can also go into negative values, which means that the event is before 1970/1/1. And 32 bit systems will run out of numbers they can display in 2038! But 64 bit systems can keep counting seconds for billions of years into the past/future.

`time()` does not take in any arguments and gives back UNIX timestamp in seconds. This function gives back INT.

`date()` takes in two arguments `$date_or_time_format = 'Y-n-j H:i:s';` and `$unix_timestamp = 1791986362;` `date('H:i:s', $unix_timestamp);`




