# arrayDepth
Count the depth of your array.<br>
```java
int arrayDepth( Array $_array )
```
## Parameters
* **array**: The array you want to know the depth value.

## Return Values
The depth value.

## Examples
```php
<?php
$array1 = ["hello"];
$array2 = ["hello", ["hello"]];
$array3 = ["hello", [["hello"]]];
echo arrayDepth($array1);// 1
echo arrayDepth($array2);// 2
echo arrayDepth($array3);// 3
?>
```
