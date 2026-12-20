---
title: math
description: Constants, trigonometry, powers, rounding, and numeric helpers.
sidebar:
  order: 1
---

```chord
import "math";
```

Most functions in `math` take and return `float`. The four functions that commonly work on both integers and floats (`abs`, `min`, `max`, `clamp`) include `_i` variants for `int`.

## Constants

| Name | Type | Value |
| --- | --- | --- |
| `PI` | `float` | `3.141592653589793` |
| `TAU` | `float` | `6.283185307179586` (`2 * PI`) |
| `E` | `float` | `2.718281828459045` |

## Trigonometry

| Function | Returns | Description |
| --- | --- | --- |
| `sin(float x)` | `float` | Sine of `x` (radians) |
| `cos(float x)` | `float` | Cosine of `x` (radians) |
| `tan(float x)` | `float` | Tangent of `x` (radians) |
| `asin(float x)` | `float` | Arcsine in radians |
| `acos(float x)` | `float` | Arccosine in radians |
| `atan(float x)` | `float` | Arctangent in radians |
| `atan2(float y, float x)` | `float` | Two-argument arctangent in radians |

## Powers, Roots & Logarithms

| Function | Returns | Description |
| --- | --- | --- |
| `sqrt(float x)` | `float` | Square root of `x` |
| `pow(float base, float exp)` | `float` | `base` raised to `exp` |
| `exp(float x)` | `float` | `e^x` |
| `log(float x)` | `float` | Natural logarithm (base `e`) |
| `log2(float x)` | `float` | Base-2 logarithm |
| `log10(float x)` | `float` | Base-10 logarithm |

## Rounding & Helpers

| Function | Returns | Description |
| --- | --- | --- |
| `floor(float x)` | `float` | Largest integer value `<= x` |
| `ceil(float x)` | `float` | Smallest integer value `>= x` |
| `round(float x)` | `float` | Nearest integer value |
| `abs(float x)` / `abs_i(int x)` | `float` / `int` | Absolute value |
| `min(float a, float b)` / `min_i(int a, int b)` | `float` / `int` | Smaller of two values |
| `max(float a, float b)` / `max_i(int a, int b)` | `float` / `int` | Larger of two values |
| `clamp(float x, float lo, float hi)` / `clamp_i(int x, int lo, int hi)` | `float` / `int` | Restricts `x` to `[lo, hi]` |
| `lerp(float a, float b, float t)` | `float` | Linear interpolation `a + (b - a) * t` |
| `hypot(float x, float y)` | `float` | Euclidean distance `sqrt(x*x + y*y)` |

## Example

```chord
import "math";

func note_freq(int semitones_from_a4) float {
	return 440.0 * math.pow(2.0, float(semitones_from_a4) / 12.0);
}

func main() {
	println("A4:", note_freq(0), "Hz");
	println("C5:", math.round(note_freq(3)), "Hz");
	println("Clamped:", math.clamp(1.5, -1.0, 1.0));
}
```