# minifyOutput
Compress html code.<br>
```java
String minifyOutput( String $_buffer )
```

## Parameters
* **$_buffer**: The string of html you want to compress.

## Return Values
Return a string of html compressed.

## Examples
```php
<?php
$temp = minifyOutput("<div>   </div>"); // $temp === "<div></div>"
?>
```
