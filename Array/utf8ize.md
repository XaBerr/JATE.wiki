# utf8ize
Convert the contents of your array from the ISO-8859-1 encoding to UTF-8.<br>
```java
Array utf8ize ( Array $_array )
```

## Parameters
* **array**: The array to convert.

## Return Values
The array converted.

## Examples
```php
<?php
$array = ["hello", ["world", "!"]];
$utf8array = utf8ize($array);
?>
```
