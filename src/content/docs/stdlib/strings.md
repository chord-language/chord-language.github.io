---
title: strings
description: Searching, trimming, splitting, case conversion, and number parsing.
sidebar:
  order: 4
---

```chord
import "strings";
```

`strings` provides helper functions for working with `string` primitive values. Since `string`s are immutable, functions like `trim` and `to_upper` return a new `string` rather than modifying the original in place. Case conversion handles ASCII letters (A-Z, a-z).

:::tip[Tip]
When parsing `read_line()` input into numbers, use `strings.parse_int()` or `strings.parse_float()`. Built-in casts like `int()` and `float()` do not parse `string`s.
:::

## Character Checks

| Function | Returns | Description |
| --- | --- | --- |
| `is_digit(char c)` | `bool` | `true` for `'0'` through `'9'` |
| `is_alpha(char c)` | `bool` | `true` for `'a'..'z'` or `'A'..'Z'` |
| `is_space(char c)` | `bool` | `true` for `' '`, `'\t'`, `'\r'`, `'\n'` |

## Searching

| Function | Returns | Description |
| --- | --- | --- |
| `index_of(string s, string sub)` | `int` | First index of `sub` in `s`, or `-1` if missing |
| `last_index_of(string s, string sub)` | `int` | Last index of `sub` in `s`, or `-1` if missing |
| `contains(string s, string sub)` | `bool` | `true` if `sub` appears anywhere in `s` |
| `starts_with(string s, string prefix)` | `bool` | `true` if `s` begins with `prefix` |
| `ends_with(string s, string suffix)` | `bool` | `true` if `s` ends with `suffix` |

## Trimming & Case

| Function | Returns | Description |
| --- | --- | --- |
| `trim_left(string s)` | `string` | Removes leading ASCII whitespace |
| `trim_right(string s)` | `string` | Removes trailing ASCII whitespace |
| `trim(string s)` | `string` | Removes leading and trailing ASCII whitespace |
| `to_upper(string s)` | `string` | Converts ASCII lowercase letters to uppercase |
| `to_lower(string s)` | `string` | Converts ASCII uppercase letters to lowercase |

## Splitting, Joining & Editing

| Function | Returns | Description |
| --- | --- | --- |
| `split(string s, string sep)` | `string[]` | Splits `s` on `sep`. If `sep == ""`, splits into single-character strings |
| `join(string[] parts, string sep)` | `string` | Joins `parts` with `sep` between elements |
| `replace(string s, string old, string new_str)` | `string` | Replaces all occurrences of `old` with `new_str` (no-op if `old == ""`) |
| `repeat(string s, int count)` | `string` | Repeats `s` `count` times (`""` if `count <= 0`) |

## Number Parsing

| Function | Returns | Description |
| --- | --- | --- |
| `parse_int(string s)` | `int` | Trims whitespace and parses a signed integer. Panics if invalid |
| `parse_float(string s)` | `float` | Trims whitespace and parses a float (supports `1.5e2`). Panics if invalid |

## Example

```chord
import "strings";

func main() {
	string raw = "  C4, E4, G4  ";
	string[] notes = strings.split(strings.trim(raw), ", ");
	println(strings.join(notes, " - "));
	println(strings.parse_int("  -42 "), strings.parse_float("1.5e2"));
}
```