---
title: rand
description: Pseudo-random number generation using PCG32.
sidebar:
  order: 2
---

```chord
import "rand";
```

`rand` implements the PCG32 (`PCG-XSH-RR`) generator inside a `Rand` `note`. Because Chord has no mutable global variables, create a `Rand` instance once and call methods on it.

:::caution[Warning]
`rand` is meant for games, music, and simulations. Do not use it for passwords, tokens, or security as it's not crytographically secure
:::

## Creating a Generator

| Method | Returns | Description |
| --- | --- | --- |
| `seeded()` | `Rand` | Creates a generator seeded from the system nanosecond clock |
| `Rand(int seed)` | `Rand` | Creates a deterministic generator from `seed` |

## `Rand` Methods

| Method | Returns | Description |
| --- | --- | --- |
| `raw()` | `int` | Non-negative 63-bit random integer |
| `next_u32()` | `int` | Random unsigned 32-bit value stored in `int` (`0..4294967295`) |
| `random()` | `float` | Random float in `[0.0, 1.0)` |
| `uniform(float lo, float hi)` | `float` | Random float in `[lo, hi)`. Panics if `lo >= hi` |
| `chance(float prob)` | `bool` | Returns `true` with probability `prob` |
| `range(int lo, int hi)` | `int` | Random int in `[lo, hi)`. Panics if `lo >= hi` |
| `randint(int lo, int hi)` | `int` | Random int in `[lo, hi]` (inclusive). Panics if `lo > hi` |
| `choice_int(int[] items)` | `int` | Random element from `items`. Panics if empty |
| `choice_str(string[] items)` | `string` | Random element from `items`. Panics if empty |

For slices of custom `note` or `chord` types, index with `range`:

```chord
Tone picked = tones[rng.range(0, len(tones))];
```

## Example
```chord
import "rand";

func main() {
	rand.Rand rng = rand.seeded();
	int roll = rng.randint(1, 6);
	println("Rolled: ", roll);
}
```