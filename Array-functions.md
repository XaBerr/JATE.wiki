# Array functions

## utf8ize
Convert the contents of your array from the ISO-8859-1 encoding to UTF-8.<br>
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
Convert the contents of your array from the UTF-8 encoding to ISO-8859-1.<br>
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
Convert the string of your array in string with backslashes before characters that need to be escaped. These characters are single quote ('), double quote ("), backslash (\) and NUL (the NULL byte).<br>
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
Convert all applicable characters in your array in to HTML entities.<br>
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
# Array functions

## utf8ize
Convert the contents of your array from the ISO-8859-1 encoding to UTF-8.<br>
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
Convert the contents of your array from the UTF-8 encoding to ISO-8859-1.<br>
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
Convert the string of your array in string with backslashes before characters that need to be escaped. These characters are single quote ('), double quote ("), backslash (\) and NUL (the NULL byte).<br>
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
## arrayDepth
Count the depth of your array.<br>
`int arrayDepth( array $_array )`
### Parameters
* **array**: The array you want to know the depth value.
### Return Values
The depth value.
### Examples
```
<?php
$array1 = ["hello"];
$array2 = ["hello", ["hello"]];
$array3 = ["hello", [["hello"]]];
echo arrayDepth($array1);// 1
echo arrayDepth($array2);// 2
echo arrayDepth($array3);// 3
?>
```

## arrayDump
Dumps information about a array.<br>
`void arrayDump( array $_array, string $_name, string $_tabulation )`
### Parameters
* **array**: The array you want to dump.
* **name**: The name of the array you want to print. Default value is "Array".
* **tabulation**: The tabulation you want in the dump. Default value is "&nbsp;&nbsp;".
### Return Values
Print on video.
### Examples
```
<?php
arrayDump( ["hello"]);
// Array
//   hello
?>
```
