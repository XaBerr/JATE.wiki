# jBlockFileMan
Turn on output buffering.<br>
```java
void jBlockFile( String $_path, String $_type, Array $_parameters )
```

## Parameters
* **$_path**: The path of the file you want to open.
* **$_type**: The type of the file contents, could be html, pug, jade, twig, md.
* **$_parameters**: Is an array of content for pug and twig stuff.

## Return Values
Return a string.

## Examples
```php
<?php
$temp = jBlockFileMan("bundles/views/file1.txt", "md"); // string with some markdown
?>
```
