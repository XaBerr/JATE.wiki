# arraySlash
Convert the string of your array in string with backslashes before characters that need to be escaped. These characters are single quote ('), double quote ("), backslash (\) and NUL (the NULL byte).<br>
```java
Array arraySlash( Array $_array )
```

## Parameters
* **array**: The array to convert.

## Return Values
The array converted.

## Examples
```php
<?php
$array = ["string1", "string'2"];
var_dump(arraySlash($array)); // ["string1", "string/'2"]
?>
```
