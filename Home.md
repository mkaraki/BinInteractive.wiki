## Basic Usage

```
> BinInteractive.exe <file-to-play>
```

## Prompt

```
1::00000016> command you type
^  ~~~~~~~^
Cmd No.   |
Current Position (hex)
```

## Basic Commands

### seek

```cs
seek(0x30) // Seek 0x30 forward
seek(-0x20) // Seek 0x20 backward
seek(28) // Seek 28 bytes forward
```

### pos

```cs
pos = 0x30 // Go to 0x30
pos = 0 // Go to 0
```

### read

```cs
read() // Read remain bytes. Returns `Bytes` object.
read(0x20) // Read 0x20 bytes. Returns `Bytes` object.
```

### Bytes.bitmap

```cs
read().bitmap // Display remain bytes as bitmap image.
```

### Bytes.bitmap1d

This also shows bitmap but only use 1 byte for one pixel.

```cs
read().bitmap1d // Display remain bytes as bitmap image.
```

### Bytes.ascii, utf8, utf16, utf32

```cs
read().ascii // Display remain bytes as encoded string.
read().utf8 // Display remain bytes as encoded string.
read().utf16 // Display remain bytes as encoded string.
// read().wide // Same as utf16
read().utf32 // Display remain bytes as encoded string.
```

### Bytes.magic

This may won't work with some platform.

```cs
read().magic // Guess file type with libmagic (≒ file command)
read().file // Same
```