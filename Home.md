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
seek(0x30) // Seek 0x30 bytes forward
seek(-0x20) // Seek 0x20 bytes backward
seek(28) // Seek 28 bytes forward
```

### pos

```cs
pos = 0x30 // Go to offset 0x30
pos = 0 // Go to offset 0
```

### read

```cs
read() // Read remaining bytes. Returns a `Bytes` object.
read(0x20) // Read 0x20 bytes. Returns a `Bytes` object.
```

### Bytes.bitmap

```cs
read().bitmap // Display remaining bytes as a bitmap image.
```

### Bytes.bitmap1d

This also shows a bitmap but uses 1 byte per pixel.

```cs
read().bitmap1d // Display remaining bytes as a bitmap image.
```

### Bytes.ascii, utf8, utf16, utf32

```cs
read().ascii // Display remaining bytes as an encoded string.
read().utf8 // Display remaining bytes as an encoded string.
read().utf16 // Display remaining bytes as an encoded string.
// read().wide // Same as utf16
read().utf32 // Display remaining bytes as an encoded string.
```

### Bytes.magic

This may not work on some platforms.

```cs
read().magic // Guess file type with libmagic (similar to the `file` command)
read().file // Same
```