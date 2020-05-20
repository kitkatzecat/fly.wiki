This page serves as a reference for use of the `Fly.File.php` file, which adds the FLY.FILE include.

This file adds only JavaScript methods for runtime use.

This file has the following Fly include dependencies:
* FLY.CORE
* FLY.COMMAND
* FLY.WINDOW

***

Fly.File adds the object `file` to the standard JavaScript `Fly` object (`Fly.file`). This object has the following methods and properties:

* [`get`](#get-method)
* [`set`](#set-method)
* [`string`](#string-object) (collection of methods)

***

## `get` (method)
Prompts the user to select a file via a dialog box and returns the selected file's fileprocess object, or `false` if canceled.

[[/images/Fly.File.get_454_1.png]]

This method takes the following arguments:

### (function) (`callback`)
The function that is called when the file selection dialog is closed. If the user selects a file, the file (as a fileprocess object) will be passed as the first argument. Otherwise, the first argument will be `false`.
 * Defaults to `function() {}`

### (object) (`options`)
Options for the dialog to be opened. May contain these properties:
* `path` - path to folder, starting directory when dialog is opened
  * %-variables, keywords, etc. are supported
  * Defaults to `%FLY.USER.PATH%`
* `types` - array, types of files to show in the dialog when the user is selecting
   * Accepts file type extensions (`txt`,`png`,etc.) as well as MIME types (`image/`,`text/`)
     * MIME types use fuzzy matching, so incomplete types such as `image/` will match any image type
   * The "Any (\*.\*)" options is always available, allowing the user to bypass type filtering, so applications should still check if the file returned is a supported type
   * Defaults to "All Supported Types (...)" (matches any of the provided extensions or MIME types) if types are provided, or "Any (\*.\*)" if none are provided

All properties are optional for the options argument, but the arguments must be ordered in this way when the function is called.

### Example call:
```javascript
Fly.file.get(function(result) {
	if (result) {
		// You now have a file!
	} else {
		// Failed
	}
}, {path:'./'});
```

***

## `set` (method)
Prompts the user to select a folder, name, and (optionally) type for a file via a dialog box and returns the selected file's properties as an object, or `false` if canceled.

[[/images/Fly.File.set_454_1.png]]

This method takes the following arguments:

### (function) (`callback`)
The function that is called when the file selection dialog is closed. If the user selects a file, the file's properties will be passed as the first argument. Otherwise, the first argument will be `false`.
 * Defaults to `function() {}`
 * The file's properties, if passed, will be passed as an object with the following properties:
   * `path` - the path to the folder selected by the user, in relative form (./)
   * `file` - the path to the file selected by the user, in relative form
   * `name` - the name of the file selected by the user, including the extension
   * `extension` - the extension for the file selected by the user, or blank if none
     * It is possible for this field to be blank but an extension still specified in the other fields, such as if the user selects the "Any (\*.\*)" option but types their own extension at the end of the file name

### (object) (`options`)
Options for the dialog to be opened. May contain these properties:
* `path` - string/path to folder, starting directory when dialog is opened
  * %-variables, keywords, etc. are supported
  * Defaults to `%FLY.USER.PATH%`
* `name` - string, the default name for the file to be shown in the dialog's text box
  * Defaults to "Untitled"
* `extensions` - array, file extensions for file to be saved
  * User can choose between any of the given extensions
  * No extension (represented as "Any (\*.\*)") is always an available option
  * Defaults to the first in the array, or none if none are given
  * If the user gives a valid file name with the chosen extension at the end, the extension will not be appended (so that it does not appear twice)

All properties are optional for the options argument, but the arguments must be ordered in this way when the function is called.

When the user is selecting the file name, the following characters are disallowed:
```
\ / ' " ? + = & | * : < > , % `
```

_On the way - This function will not currently ask a user if they want to overwrite a file if it exists, but that functionality is on the way._

### Example call:
```javascript
Fly.file.set(function(result) {
	if (result) {
		// You now have the properties for your new file!
	} else {
		// Failed
	}
}, {path:'./',extensions:['txt','png','mp3']});
```

***

## `string` (object)
Contains functions useful when manipulating file-related strings.

This object contains the following methods:

### `name` (method)
Takes a string of a path to a file and returns the file's name without its path.
```javascript
Fly.file.string.name('./users/someone/Media/file.png');
```
```
file.png
```

### `path` (method)
Takes a string of a path to a file and returns the file's path without its name.
```javascript
Fly.file.string.path('./users/someone/Media/file.png');
```
```
./users/someone/Media/
```

### `bname` (method)
Takes a string of a path to a file or a file name and returns the file's name without its extension. (Similar to the `bname` property of a fileprocess object)
```javascript
Fly.file.string.bname('./users/someone/Media/file.png');
Fly.file.string.bname('file.png');
```
```
file
file
```

### `extension` (method)
Takes a string of a path to a file or a file name and returns the file's extension.
```javascript
Fly.file.string.extension('./users/someone/Media/file.png');
Fly.file.string.extension('file.png');
```
```
png
png
```

### `trimslashes` (method)
Takes a string of a path to a file and returns the same string with all instances of repeating slashes reduced to one. (Similar to the `trimslashes` method provided by Fly.Core in PHP)

**Warning: When using this function, be careful that you aren't removing the double slashes in URL protocols!**

```javascript
Fly.file.string.trimslashes('.//users////someone/Media//file.png');
```
```
./users/someone/Media/file.png
```

