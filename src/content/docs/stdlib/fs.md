---
title: fs
description: Reading, writing, checking, and listing files and directories.
sidebar:
  order: 5
---

```chord
import "fs";
```

The `fs` module lets you interact with the operating system's filesystem (not to be confused with the [`os`](/stdlib/os/) module). This module allows you to read and write files on the host machine's system.

:::caution[Warning]
Because Chord has no `try/catch`, file errors (such as reading a missing file) trigger a runtime panic with source location and stack trace. Use `fs.exists(path)` first when a file might not exist.
:::

## Text I/O

| Function | Returns | Description |
| --- | --- | --- |
| `read_text(string path)` | `string` | Reads the entire file as a string |
| `write_text(string path, string content)` | `void` | Creates or overwrites the file with `content` |
| `append_text(string path, string content)` | `void` | Appends `content` to the end of the file (creating it if missing) |
| `read_lines(string path)` | `string[]` | Reads text, normalizes `\r\n` to `\n`, and splits into lines |
| `write_lines(string path, string[] lines)` | `void` | Joins `lines` with `\n` and writes to the file |

## Binary I/O

| Function | Returns | Description |
| --- | --- | --- |
| `read_bytes(string path)` | `byte[]` | Reads raw bytes from the file |
| `write_bytes(string path, byte[] data)` | `void` | Creates or overwrites the file with raw bytes |

## Files & Directories

| Function | Returns | Description |
| --- | --- | --- |
| `exists(string path)` | `bool` | `true` if the path exists |
| `is_dir(string path)` | `bool` | `true` if the path exists and is a directory |
| `list_dir(string path)` | `string[]` | Lists entry names inside the directory |
| `mkdir(string path)` | `void` | Creates the directory and any missing parent directories |
| `remove(string path)` | `void` | Deletes a file or empty directory |

## Example

```chord
import "fs";

func main() {
	string path = "notes.txt";
	fs.write_lines(path, ["C4", "E4", "G4"]);

	if (fs.exists(path)) {
		for (string line in fs.read_lines(path)) {
			println(line);
		}
	}
}
```