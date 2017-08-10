# unutf8ize
Convert the contents of your array from the UTF-8 encoding to ISO-8859-1.<br>
```java
Array unutf8ize( Array $_array )
```

## Parameters
* **array**: The array to convert.

## Return Values
The array converted.

## Examples
```php
<?php
$array = ["hello", ["world", "!"]];
$isoArray = unutf8ize($array);
?>
```
