---
title: time
description: Timestamps, sleeping, and elapsed stopwatch timing.
sidebar:
  order: 3
---

```chord
import "time";
```

`time` implements timestamps, sleeping during execution and the `Stopwatch` note, which can be used to track elapsed time. Most functions in the `time` module do not require you to create a `Stopwatch` `note`, only the specific `Stopwatch` methods do. 

## Constants

| Name | Type | Value |
| --- | --- | --- |
| `NS_PER_MS` | `int` | `1_000_000` |
| `NS_PER_SEC` | `int` | `1_000_000_000` |

## Functions

| Function | Returns | Description |
| --- | --- | --- |
| `now_ns()` | `int` | Current Unix timestamp in nanoseconds |
| `now_ms()` | `int` | Current Unix timestamp in milliseconds |
| `elapsed_ms(int start_ms)` | `int` | Returns `now_ms() - start_ms` |
| `sleep_ms(int ms)` | `void` | Sleeps for `ms` milliseconds (no-op if `<= 0`) |
| `sleep(float seconds)` | `void` | Sleeps for `seconds` (no-op if `<= 0.0`) |

## `Stopwatch` Note

`Stopwatch` records a start time in nanoseconds when initialized.

| Method | Returns | Description |
| --- | --- | --- |
| `Stopwatch()` | `Stopwatch` | Starts a new stopwatch at the current time |
| `reset()` | `void` | Resets the start time to now |
| `elapsed_ns()` | `int` | Elapsed time in nanoseconds |
| `elapsed_ms()` | `int` | Elapsed time in milliseconds |
| `elapsed_s()` | `float` | Elapsed time in seconds |

## Example

```chord
import "time";

func main() {
	time.Stopwatch sw = time.Stopwatch();
	time.sleep(0.25);
	println("Slept for", sw.elapsed_ms(), "ms");

	sw.reset();
	time.sleep_ms(50);
	println("Second sleep:", sw.elapsed_s(), "s");
}
```