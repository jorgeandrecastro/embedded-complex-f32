# embedded-complex-f32

`f32` complex numbers for `no_std` embedded systems.

**No C dependencies · No `unsafe` · Square root via [`embedded-f32-sqrt`](https://crates.io/crates/embedded-f32-sqrt)**

[![Crates.io](https://img.shields.io/crates/v/embedded-complex-f32)](https://crates.io/crates/embedded-complex-f32)
[![Docs.rs](https://docs.rs/embedded-complex-f32/badge.svg)](https://docs.rs/embedded-complex-f32)

[![License: MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT%20or%20Apache--2.0-blue.svg)](https://opensource.org/licenses/MIT)
---

## Features

- Full arithmetic: `+`, `-`, `*`, `/` (native Rust operators)
- `f32` scalar operations: `z + 1.0`, `z * 2.0`, etc.
- Magnitude (norm), squared magnitude, conjugate
- Integer power (`powi`) using fast exponentiation
- Complex square root (`csqrt`)
- Reciprocal (`inv`), checked division (`checked_div`)
- Robust handling of NaN / Infinity (IEEE 754)
- `Display` and `Debug` via `core::fmt`
- Conversions from `f32` and `(f32, f32)`, and into `(f32, f32)`

## Out of scope

`arg()`, `to_polar()`, `from_polar()`, `exp()`, and `ln()` require precise
trigonometric functions. Use `libm` or `micromath` for your target and build
these operations on top of this type.

---

## Installation

```toml
[dependencies]
embedded-complex-f32 = "0.2"
```

---

## Quick start

```rust
use embedded_complex_f32::Complex;

let a = Complex::new(3.0, 4.0);   // 3 + 4i
let b = Complex::new(1.0, -1.0);  // 1 - i

// Basic arithmetic
let sum  = a + b;   // 4 + 3i
let diff = a - b;   // 2 + 5i
let prod = a * b;   // 7 + i
let quot = a / b;   // NaN + NaN·i if |b| == 0; prefer checked_div

// Magnitude and conjugate
assert!((a.norm() - 5.0).abs() < 1e-4);  // |3 + 4i| = 5
assert_eq!(a.conj(), Complex::new(3.0, -4.0));

// Safe division
match a.checked_div(b) {
    Ok(r)  => { /* utiliser r */ }
    Err(e) => { /* ComplexError::DivisionByZero */ }
}
```

---

## API reference

### Constants

```rust
Complex::ZERO   // 0 + 0i
Complex::ONE    // 1 + 0i
Complex::I      // 0 + 1i
```

### Constructors and accessors

```rust
Complex::new(re: f32, im: f32) -> Complex

z.re() -> f32    // real part
z.im() -> f32    // imaginary part

z.is_nan()      -> bool
z.is_infinite() -> bool
z.is_finite()   -> bool
```

### Arithmetic

```rust
// Complex op Complex
z1 + z2    z1 - z2    z1 * z2    z1 / z2
z1 += z2   z1 -= z2   z1 *= z2   z1 /= z2

// Complex op f32
z + 1.0    z - 1.0    z * 2.0    z / 2.0

// Negation
-z
```

### Algebraic operations

```rust
// Conjugate: re - im·i
z.conj() -> Complex

// Magnitude: √(re² + im²)
z.norm() -> f32

// Squared magnitude: re² + im² (avoids the square root)
z.norm_sq() -> f32

// Checked division
z.checked_div(rhs: Complex) -> Result<Complex, ComplexError>

// Reciprocal: 1 / self
z.inv() -> Result<Complex, ComplexError>

// Complex square root
z.csqrt() -> Result<Complex, ComplexError>
//   Complex::new( 9.0, 0.0).csqrt() -> Ok(3.0 + 0.0i)
//   Complex::new(-1.0, 0.0).csqrt() -> Ok(0.0 + 1.0i)

// Integer power (negative n is allowed)
z.powi(n: i32) -> Result<Complex, ComplexError>
//   Complex::I.powi(4)              -> Ok(1.0 + 0.0i)
//   Complex::new(2.0, 0.0).powi(-1) -> Ok(0.5 + 0.0i)
```

### Conversions

```rust
Complex::from(3.0f32)             // 3.0 + 0.0i
Complex::from((1.0f32, -2.0f32))  // 1.0 - 2.0i

let (re, im): (f32, f32) = z.into();
```

### Error handling

```rust
use embedded_complex_f32::ComplexError;

match z.checked_div(w) {
    Ok(result)                        => { /* ... */ }
    Err(ComplexError::DivisionByZero) => { /* |w| == 0 */ }
    Err(ComplexError::NegativeInput)  => { /* invalid input for √ */ }
    Err(ComplexError::Undefined)      => { /* NaN propagated */ }
}
```

---

## Examples

### IIR filter (complex pole)

```rust
use embedded_complex_f32::Complex;

// Pole supplied in Cartesian form by the caller
let pole = Complex::new(0.8, 0.3);

// One step: y[n] = x[n] + pole * y[n-1]
fn iir_step(x: f32, y_prev: Complex, pole: Complex) -> Complex {
    Complex::from(x) + pole * y_prev
}
```

### Integer power

```rust
use embedded_complex_f32::Complex;

// (1 + i)^8 = 16
let z = Complex::new(1.0, 1.0);
let r = z.powi(8).unwrap();
assert!((r.re() - 16.0).abs() < 1e-3);
assert!(r.im().abs() < 1e-3);
```

### Square root

```rust
use embedded_complex_f32::Complex;

// Verify that s² == z
let z = Complex::new(3.0, 4.0);
let s = z.csqrt().unwrap();
let back = s * s;
assert!((back.re() - 3.0).abs() < 1e-4);
assert!((back.im() - 4.0).abs() < 1e-4);
```

---

## Numerical accuracy

All operations use native IEEE 754 `f32` arithmetic; this crate introduces no
trigonometric approximations.

| Operation | Accuracy |
|-----------|-----------|
| `+`, `-`, `*`, `/` | arrondi IEEE 754 f32 |
| `norm`, `norm_sq` | arrondi IEEE 754 f32 |
| `csqrt` | < 1e-4 (via `embedded-f32-sqrt`) |
| `powi` | accumulation d'arrondi f32 |

---

## `no_std`

`#![no_std]`: uses only `core`. Compatible with any embedded Rust target,
including ARM Cortex-M, RISC-V, and AVR. No feature flags are required.

---

## Tested on the Waveshare 2350B
````rust 
let z = Complex::new(-1.0, 0.0);
```` 
This correctly gives z = −1 + 0i, |z| = (−1)² + 0² = 1, z² = (−1)² = 1, and sqrt = 0 + 1i.

**⚠️ A subtle (but important) detail**

There are two solutions: i and −i. The `csqrt` function follows a convention
based on the sign of `im`, which is perfectly fine.

## 🛡️ License

Licensed under either of:

    MIT license (http://opensource.org/licenses/MIT)

    Apache License, Version 2.0 (http://www.apache.org/licenses/LICENSE-2.0)

at your option.

## 🦅 About

Developed by Jorge Andre Castro.