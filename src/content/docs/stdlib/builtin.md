---
title: builtins
description: Global built-in functions and explicit type conversions available everywhere in Chord.
sidebar:
  order: 0
---

Built-in functions and type conversions are available globally in every `.chr` file with no `import` statement required.

:::caution[Important]
Built-in function calls take priority over user-defined functions with the same name; you cannot shadow built-in functions like `len`, `str`, or `println`.
:::

## I/O, Length, Bytes & Panics

| Function | Returns | Description |
| --- | --- | --- |
| `print(x, ...)` | `void` | Prints one or more primitive values (space-separated) without a trailing newline |
| `println(...)` | `void` | Prints zero or more primitive values (space-separated) followed by a newline |
| `read_line()` | `string` | Reads one line from standard input (trailing newline stripped) |
| `len(x)` | `int` | Length of a `string`, fixed array `Type[N]`, or slice `Type[]` |
| `bytes(string s)` | `byte[]` | Converts a `string` into a slice of its underlying `byte`s |
| `str_from_bytes(byte[] b)` | `string` | Converts a `byte[]` slice back into a `string` |
| `panic(string msg)` | `void` | Aborts execution with `msg`, source underline, and a stack trace |

:::tip[Tip]
Panics in Chord immediately exit with `msg` and a stack trace. It is recommended to handle normal errors in your own logic and save `panic()` explicitly for unrecoverable crashes, similar to Go.
:::


## Type Conversions

Chord performs no implicit type coercion. Use these explicit conversions instead:

| Conversion | Returns | Accepted Inputs | Notes |
| --- | --- | --- | --- |
| `int(x)` | `int` | `int`, `float`, `bool`, `char`, `byte` | Truncates floats; converts `char` to ASCII code (`'5'` -> `53`) |
| `float(x)` | `float` | `int`, `float`, `byte` | Exact integer-to-float conversion |
| `bool(x)` | `bool` | `bool`, `int`, `byte` | Strict: `0` is `false`, non-zero is `true` (rejects `string` and `float`) |
| `str(x)` | `string` | Any primitive | `str('a')` gives `"a"`; `str(byte(65))` gives `"65"` |
| `char(x)` | `char` | `char`, `byte`, `int` | Uses the lower 8 bits |
| `byte(x)` | `byte` | `byte`, `char`, `int` | Unsigned `0..255` (wraps lower 8 bits) |

## Example

```chord
func main() {
	print("Enter your name: ");
	string name = read_line();
	if (len(name) == 0) {
		panic("name cannot be empty");
	}

	byte[] raw = bytes(name);
	println("Hello,", str_from_bytes(raw), "| length:", len(raw));
}
```