# Block functions

## jBlock
Turn on output buffering.<br>
`void utf8ize ()`
### Parameters
### Return Values
### Examples
```
<?php
jBlock();
?>
<div>
</div>
<?php
$temp = jBlockEnd(); // $temp === "<div></div>"
?>
```

## jBlockClose
Alias for jBlockEnd

## jBlockEnd
Get current buffer contents and delete current output buffer.<br>
`void jBlockEnd( string $_type = "html", array $_parameters )`
### Parameters
* **$_type**: The type of the buffer contents, could be html, pug, jade, twig, md.
* **$_parameters**: Is an array of content for pug and twig stuff.
### Return Values
Return a string of html.
### Examples
```
<?php
jBlock();
?>
.content
<?php
$temp = jBlockEnd("pug"); // $temp === "<div class='content'></div>"
?>
```

## jBlockFile
Turn on output buffering.<br>
`void jBlockFile( string $_path, array $_parameters )`
### Parameters
* **$_path**: The path of the file you want to open.
* **$_parameters**: Is an array of content for pug and twig stuff.
### Return Values
Return a string of html.
### Examples
```
<?php
$temp = jBlockFile("bundles/views/file1.twig"); // string with some html
?>
```

## jBlockFileMan
Turn on output buffering.<br>
`void jBlockFile( string $_path, string $_type, array $_parameters )`
### Parameters
* **$_path**: The path of the file you want to open.
* **$_type**: The type of the file contents, could be html, pug, jade, twig, md.
* **$_parameters**: Is an array of content for pug and twig stuff.
### Return Values
Return a string.
### Examples
```
<?php
$temp = jBlockFileMan("bundles/views/file1.txt", "md"); // string with some markdown
?>
```

## minifyOutput
Compress html code.<br>
`string minifyOutput( string $_buffer)`
### Parameters
* **$_buffer**: The string of html you want to compress.
### Return Values
Return a string of html compressed.
### Examples
```
<?php
$temp = minifyOutput("<div>   </div>"); // $temp === "<div></div>"
?>
```
