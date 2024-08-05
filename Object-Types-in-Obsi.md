Here are all of the objects listed in Obsi at the version of 2.0.0:

* [obsi.Image](#obsiimage)
* [obsi.Palette](#obsipalette)
* [obsi.Audio](#obsiaudio)
* [obsi.Canvas](#obsicanvas)
* [obsi.Scene](#obsiscene)
* [obsi.File](#obsifile)
* [obsi.FileInfo](#obsifileInfo)


### obsi.Image

Fields:
```lua
{
width: number,
height: number,
data: number[][]
}
```

### obsi.Palette

Fields:
```lua
{
data: number[][]
}
```

### obsi.Audio

Fields:
```lua
{
name: string
description: string
bpm: number
duration: number
notes: note[]
}
```

### obsi.Canvas

Fields:
```lua
{
clear: function(self),
setPixel: function(self, x: number, y: number, color: number),
getPixel: function(self, x: number, y: number) -> number,
data: number[][],
height: number,
width: number,
}
```

### obsi.Scene

Fields:
```lua
{
objects: table[],
variables: table,
setVariable: function(self, name: string, value: any),
getVariable: function(self, name: string) -> any
}
```

### obsi.File

Fields:
```lua
{
open: function(mode: fileMode) -> (boolean, string?), -- Opens the file with the specified mode.
getMode: function() -> fileMode -- Returns the current file mode.
write: function(data: string, size?: number) -> (boolean, string?), -- Writes data to the file.
flush: function() -> (boolean, string?), -- Flushes the file's buffer.
read: function(count?: number) -> (string|nil, string?), -- Reads from the file.
lines: function() -> function, -- Returns an iterator for reading the file line by line.
seek: function(pos: number), -- Sets the file's position.
tell: function() -> number, -- Returns the current file position.
close: function() -- Closes the file.
}
```

### obsi.FileInfo

```lua
{
type: "directory"|"file", -- The type of the item (directory or file).
size: number, -- The size of the file in bytes.
modtime: number, -- The last modification time.
createtime: number, -- The creation time.
readonly: boolean -- Whether the file is read-only.
}
```