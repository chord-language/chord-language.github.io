---
title: os
description: Command-line arguments, environment variables, working directory, and exit codes.
sidebar:
  order: 6
---

```chord
import "os";
```
The `os` module allows you to interact with the host machine's operating system, letting you read CLI arguments and inspect the environment. In `v0.1`, this module cannot spawn external shell commands or modify environment variables.

## Functions

| Function | Returns | Description |
| --- | --- | --- |
| `args()` | `string[]` | Command-line arguments passed to the script (`args()[0]` is the script path) |
| `get_env(string key)` | `string` | Value of environment variable `key`, or `""` if unset |
| `cwd()` | `string` | Current working directory |
| `platform()` | `string` | OS name: `"windows"`, `"linux"`, or `"darwin"` |
| `exit(int code)` | `void` | Exits the process immediately with status `code` |

## Example

```chord
import "os";

func main() {
	string[] a = os.args();
	println("Platform:", os.platform());
	println("CWD:", os.cwd());
	for (int i, string arg in a) {
		println("arg", i, "=", arg);
	}
}
```