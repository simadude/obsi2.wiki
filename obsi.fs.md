This is a filesystem module for handling file and directory operations in Obsi 2.

Functions of obsi.keyboard:
|function|description|
|----------|-------------|
|[obsi.fs.createDirectory](#obsifscreatedirectory)|Creates a new directory.|
|[obsi.fs.getDirectoryItems](#obsifsgetdirectoryitems)|Returns a list of items in a directory.|
|[obsi.fs.newFile](#obsifsnewfile)|Creates a new obsi.File object.|
|[obsi.fs.getInfo](#obsifsgetinfo)|Returns information about a file or directory.|
|[obsi.fs.read](#obsifsread)|Reads the contents of a file.|
|[obsi.fs.write](#obsifswrite)|Writes data to a file.|
|[obsi.fs.remove](#obsifsremove)|Removes a file or directory.|
|[obsi.fs.lines](#obsifslines)|Returns an iterator for reading a file line by line.|

## Functions

### obsi.fs.createDirectory

Creates a new directory.

Declared as:
```lua
obsi.fs.createDirectory(dirPath: string) -> boolean, string?
```

### obsi.fs.getDirectoryItems

Returns a list of items in a directory.

Declared as:
```lua
obsi.fs.getDirectoryItems(dirPath: string) -> table|nil, string?
```

### obsi.fs.newFile

Creates a new obsi.File object. Does not necessarily create a new file. Needs to be opened manually for writing.

Declared as:
```lua
obsi.fs.newFile(filePath: string, fileMode?: fileMode) -> obsi.File?, string?
```

### obsi.fs.getInfo

Returns information about a file or directory.

Declared as:
```lua
obsi.fs.getInfo(filePath: string) -> obsi.FileInfo?
```

### obsi.fs.read

Returns contents of the file in the form of a string. If the file can't be read, then nil and an error message is returned.

Declared as:
```lua
obsi.fs.read(filePath: string) -> string|nil, nil|string
```

### obsi.fs.write

Writes data to a file.

Declared as:
```lua
obsi.fs.write(filePath: string, data: string) -> boolean, string?
```

### obsi.fs.remove

Removes a file or directory.

Declared as:
```lua
obsi.fs.remove(path: string) -> boolean, string?
```

### obsi.fs.lines

Returns an iterator, similar to `io.lines`. If the file can't be read, then the function errors.

Declared as:
```lua
obsi.fs.lines(filePath: string) -> function(): string|nil
```