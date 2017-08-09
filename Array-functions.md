# Array functions

## utf8ize
Convert the contents of your array from the ISO-8859-1 encoding to UTF-8.
`array utf8ize ( array $_array )`
### Parameters
* **array**: The array to convert.
### Return Values
The array converted.
### Examples
```
<?php
$array = ["hello", ["world", "!"]];
$utf8array = utf8ize($array);
?>
```

## unutf8ize
Convert the contents of your array from the UTF-8 encoding to ISO-8859-1.
`array unutf8ize( array $_array )`
### Parameters
* **array**: The array to convert.
### Return Values
The array converted.
### Examples
```
<?php
$array = ["hello", ["world", "!"]];
$isoArray = unutf8ize($array);
?>
```
## arraySlash
Convert the string of your array in string with backslashes before characters that need to be escaped. These characters are single quote ('), double quote ("), backslash (\) and NUL (the NULL byte).
`array arraySlash( array $_array )`
### Parameters
* **array**: The array to convert.
### Return Values
The array converted.
### Examples
```
<?php
$array = ["string1", "string'2"];
var_dump(arraySlash($array)); // ["string1", "string/'2"]
?>
```
## arrayHtmlParser
Convert all applicable characters in your array in to HTML entities
`array arrayHtmlParser( array $_array )`
### Parameters
* **array**: The array to convert.
### Return Values
The array converted.
### Examples
```
<?php
$array = ["bold", "<b>bold</b>"];
var_dump(arrayHtmlParser($array));// ["bold", "&lt;b&gt;bold&lt;/b&gt"]
?>
```