# The extension-test Specification

## Related Documents

| Document | Purpose |
|----------|---------|
| [README.md](README.md) | What the extension is, how to build, test and release it |
| [silica.bom](silica.bom) | The bill of materials: name, version, supported compilers and targets, exported modules, dependencies |
| Silica language specification (`silica spec --path`) | The language itself. This document cites it as "Silica §N.M" |

---

## How to Read This Document

- §1 says what the extension is for and what it needs. Read it first.
- §2 lists the module you may `use`, §3 the one value shape it passes around, and §4 every function, with its exact signature and the exact failure line it writes.
- §8 is a complete test file to copy. §9 lists what must not be done. Check generated tests against both.
- §11 lists compiler defects that affect tests with floats or non-ASCII characters.
- Signatures are written as Silica declares them. A call from another module is qualified with `@` (Silica §2.2.4, §19.3): `test@equal_int64("sum", got, 5)`.

---

## 1. Introduction

### 1.1 Overview

`extension-test` is the official unit testing library for Silica. It provides checks (`equal_int64`, `ok_int64`, `equal_list_string`, ...) that compare what code produced with what a test expects, named groups to organise them, and a `report` that prints every failure by name with the values involved and gives `silica test` the `:ok` or `:fail` it needs.

### 1.2 Design Principles

- **Results are values, not output.** A check does not print. It returns a check result (§3) that counts passes and failures and holds one line per failure. Results add together, so the order a list literal is evaluated in never changes what is reported, and `report` prints failures in the order they are written.
- **Every failure says what went wrong.** Each failed check writes `<name>: got <value>, want <value>`, with values written as Silica literals (strings quoted and escaped, atoms with their colon, floats that round-trip to 15 significant digits). §4 gives the exact line of each check.
- **Concrete types, one check per type.** Silica has no generics (Silica §1.3.4), so every check exists once per type it supports: `equal_int64`, `equal_string`, `equal_list_atom`.
- **Pure.** Every function except `report` is pure and allocates nothing. Only `report` has an effect (it prints), and it runs it in its own `sequence`, so no caller declares `device_io` to use it.
- **An empty suite fails.** `report` on a list with no checks returns `:fail`, so a test that forgot its checks cannot pass.

### 1.3 Supported Compilers and Targets

| Item | Value |
|------|-------|
| Oldest compiler release tested | 999888 |
| Host targets | `macos-applesilicon`, `linux-aarch64`, `linux-x86_64` |
| Board targets | Not yet tested. The library uses no platform module; `report` prints with `print` (Silica §5.1) |
| Dependencies | None |

### 1.4 Installation

#### 1.4.1 Installing with the CLI

```bash
silica install test              # the latest release, into ./ext/test/
silica install test -v v0.1.0    # a given release
```

`silica install` drops the `extension-` prefix: the module is installed as `ext/test/test.silica`.

#### 1.4.2 Module Resolution

A folder build (`silica run .`, `silica build .`) compiles `main.silica` and the modules it reaches through `use`, found anywhere under the project folder, `ext/` included. `*_test.silica` files are never part of it, and since only tests `use test;`, the library is not compiled into the program either. (CLI releases before this rule compiled every `.silica` file under the folder, so `ext/test/test.silica` was linked into every program, unused.) Module names come from file names (Silica §19.1.1); a project must not have its own module named `test`.

**`silica test` and `ext/`.** `silica test` builds each `*_test.silica` file on its own, with the sibling files it `use`s, the modules it uses from the project's `ext/` (the nearest one at or above the test's folder), and the standard library. So `use test;` works in a project test with no setup. A CLI from before this rule (silica-cli PR #17) looks only at siblings, and the test fails with E1009 "unknown module in use: test"; update the CLI, or link the module beside the test:

```bash
ln -s ext/test/test.silica test.silica     # in the folder that holds the *_test.silica files
```

This repository's own test (`src/test_test.silica`) is unaffected: the module is its sibling.

---

## 2. Modules

### 2.1 Module Summary

| Module | Purpose | Effects | Section |
|--------|---------|---------|---------|
| `test` | Checks, groups and the report for `*_test.silica` programs | none declared; `report` prints inside its own `sequence` | §2.2, §4 |

### 2.2 `test`

#### 2.2.1 Purpose

Everything a unit test needs: checks for every built-in scalar type, strings, lists, and `(boolean, value)` result pairs; groups; the final report; and text forms of values for custom checks.

#### 2.2.2 Exports

| Family | Exports | Section |
|--------|---------|---------|
| Results | `pass/1`, `fail/2`, `check/3`, `is_true/2`, `is_false/2` | §4.1 |
| Combining and reporting | `all/1`, `group/2`, `report/2`, `passed/1`, `failed/1`, `failures/1`, `succeeded/1` | §4.2 |
| Equality | `equal_int8/3`, `equal_int16/3`, `equal_int32/3`, `equal_int64/3`, `equal_uint8/3`, `equal_uint16/3`, `equal_uint32/3`, `equal_uint64/3`, `equal_float32/4`, `equal_float64/4`, `equal_boolean/3`, `equal_char/3`, `equal_atom/3`, `equal_string/3` | §4.3 |
| Inequality | `not_equal_int64/3`, `not_equal_uint64/3`, `not_equal_char/3`, `not_equal_atom/3`, `not_equal_string/3` | §4.4 |
| Ordering | `less_*/3`, `at_most_*/3`, `greater_*/3`, `at_least_*/3`, `between_*/4` for `int64`, `uint64` and `float64` | §4.5 |
| Floating point | `is_nan_float64/2`, `is_finite_float64/2` | §4.6 |
| Strings | `has_prefix/3`, `has_suffix/3`, `has_substring/3`, `lacks_substring/3` | §4.7 |
| Lists | `equal_list_int64/3`, `equal_list_float64/4`, `equal_list_boolean/3`, `equal_list_atom/3`, `equal_list_string/3` | §4.8 |
| Result pairs | `ok_int64/3`, `ok_float64/4`, `ok_string/3`, `refused_int64/2`, `refused_float64/2`, `refused_string/2` | §4.9 |
| Text of values | `text_int64/1`, `text_uint64/1`, `text_float64/1`, `text_boolean/1`, `text_char/1`, `text_atom/1`, `text_string/1` | §4.10 |

#### 2.2.3 Dependencies

None. The module `use`s nothing.

---

## 3. Types and Shapes

### 3.1 The Check Result

Every check returns, and every combinator takes, this tuple:

```silica
(int64, int64, string)
```

| Field | Meaning |
|-------|---------|
| first | the number of checks that passed |
| second | the number of checks that failed |
| third | the failure lines, each `<name>: <reason>\n`, in the order the checks were written; `""` when none failed |

A single check is `(1, 0, "")` or `(0, 1, "<name>: <reason>\n")`. Read the fields with `test@passed`, `test@failed` and `test@failures` (§4.2) rather than destructuring.

A list of results, which `all`, `group` and `report` take, is spelled exactly:

```silica
List[(int64, int64, string), mem(normal)]
```

### 3.2 Result Pairs

The checks of §4.9 test functions that fail soft, which return `(boolean, int64)`, `(boolean, float64)` or `(boolean, string)`: `(true, value)` on success, `(false, _)` when they refuse.

### 3.3 Names and Lines

A check's `name` says what broke; it is the start of its failure line. `group` puts `<group name> / ` in front of every failure line inside it, so nested groups give `outer / inner / name: reason`. Line breaks in names and reasons are written as `\n` and `\r`, so a failure is always one line.

---

## 4. Functions

Each check below passes or fails as stated, and on failure writes exactly the line shown, where `<g>` and `<w>` are the texts of `got` and `want` (§4.10). Every check is pure.

### 4.1 Results

```silica
fn pass(name: string) -> (int64, int64, string)                      // one pass
fn fail(name: string, reason: string) -> (int64, int64, string)      // one failure: "<name>: <reason>"
fn check(name: string, ok: boolean, detail: string) -> (int64, int64, string)
fn is_true(name: string, value: boolean) -> (int64, int64, string)
fn is_false(name: string, value: boolean) -> (int64, int64, string)
```

| Function | Passes when | Failure line |
|----------|-------------|--------------|
| `pass` | always | — |
| `fail` | never | `<name>: <reason>` |
| `check` | `ok` | `<name>: <detail>` |
| `is_true` | `value` | `<name>: got false, want true` |
| `is_false` | `not value` | `<name>: got true, want false` |

`check` is the way to write a custom check: compute the condition, and build `detail` from the `text_*` functions (§4.10). `detail` is computed whether or not the check fails, so keep it cheap.

### 4.2 Combining and Reporting

```silica
fn all(results: List[(int64, int64, string), mem(normal)]) -> (int64, int64, string)
fn group(name: string, results: List[(int64, int64, string), mem(normal)]) -> (int64, int64, string)
fn report(suite: string, results: List[(int64, int64, string), mem(normal)]) -> atom
fn passed(r: (int64, int64, string)) -> int64
fn failed(r: (int64, int64, string)) -> int64
fn failures(r: (int64, int64, string)) -> string
fn succeeded(r: (int64, int64, string)) -> boolean
```

1. `all` adds the results of the list: passes and failures are summed and the failure lines joined in list order. `all` of an empty list is `(0, 0, "")`.
2. `group` is `all`, with `<name> / ` put in front of each failure line. Groups nest.
3. `report` adds the results like `all`, then prints `<suite>: <P> passed, <F> failed`, then one line `FAIL <line>` per failure, in order. When no check ran (`P + F == 0`) it also prints `FAIL no checks ran`. It returns `:ok` when `F == 0` and at least one check ran, and `:fail` otherwise. It is the only function here that prints; it does so in its own `sequence proc[device_io]`.
4. `passed`, `failed` and `failures` read the fields of a result (§3.1); `succeeded(r)` is `failed(r) == 0`.

`silica test` prints a failing test's first 40 lines of output, so the summary line comes first.

### 4.3 Equality

```silica
fn equal_int64(name: string, got: int64, want: int64) -> (int64, int64, string)
fn equal_int8(name: string, got: int8, want: int8) -> (int64, int64, string)       // also int16, int32
fn equal_uint64(name: string, got: uint64, want: uint64) -> (int64, int64, string)
fn equal_uint8(name: string, got: uint8, want: uint8) -> (int64, int64, string)    // also uint16, uint32
fn equal_float64(name: string, got: float64, want: float64, tolerance: float64) -> (int64, int64, string)
fn equal_float32(name: string, got: float32, want: float32, tolerance: float32) -> (int64, int64, string)
fn equal_boolean(name: string, got: boolean, want: boolean) -> (int64, int64, string)
fn equal_char(name: string, got: char, want: char) -> (int64, int64, string)
fn equal_atom(name: string, got: atom, want: atom) -> (int64, int64, string)
fn equal_string(name: string, got: string, want: string) -> (int64, int64, string)
```

Each passes when `got == want` and otherwise writes `<name>: got <g>, want <w>`.

Floats compare within a tolerance. `equal_float64` passes when any of these holds:

1. `got` and `want` are both NaN;
2. `got == want` (so `inf` equals `inf`, and `0.0` equals `-0.0`);
3. both are finite and `|got - want| <= tolerance`.

An infinity therefore equals only the same infinity, whatever the tolerance. Its failure line adds the difference and tolerance: `<name>: got <g>, want <w> (difference <d>, tolerance <t>)`. Pass a tolerance of `0.0` for an exact comparison. `equal_float32` widens all three values to `float64` and compares the same way.

```text
x: got 0.3, want 0.3 (difference 5.55111512312578e-17, tolerance 0.0)
```

### 4.4 Inequality

```silica
fn not_equal_int64(name: string, got: int64, other: int64) -> (int64, int64, string)
// also not_equal_uint64, not_equal_char, not_equal_atom, not_equal_string
```

Each passes when `got` differs from `other`, and otherwise writes `<name>: got <g>, want any other value`.

### 4.5 Ordering

```silica
fn less_int64(name: string, got: int64, bound: int64) -> (int64, int64, string)       // got < bound
fn at_most_int64(name: string, got: int64, bound: int64) -> (int64, int64, string)    // got <= bound
fn greater_int64(name: string, got: int64, bound: int64) -> (int64, int64, string)    // got > bound
fn at_least_int64(name: string, got: int64, bound: int64) -> (int64, int64, string)   // got >= bound
fn between_int64(name: string, got: int64, lo: int64, hi: int64) -> (int64, int64, string)  // lo <= got <= hi
```

The same five exist for `uint64` (`less_uint64`, ...) and `float64` (`less_float64`, ...), with every argument of that type. Failure lines:

| Check | Failure line |
|-------|--------------|
| `less_*` | `<name>: got <g>, want < <bound>` |
| `at_most_*` | `<name>: got <g>, want <= <bound>` |
| `greater_*` | `<name>: got <g>, want > <bound>` |
| `at_least_*` | `<name>: got <g>, want >= <bound>` |
| `between_*` | `<name>: got <g>, want <lo> to <hi> (inclusive)` |

Every ordering check on a NaN fails, because every comparison with NaN is false.

### 4.6 Floating Point

```silica
fn is_nan_float64(name: string, got: float64) -> (int64, int64, string)      // "<name>: got <g>, want nan"
fn is_finite_float64(name: string, got: float64) -> (int64, int64, string)   // "<name>: got <g>, want a finite number"
```

`is_finite_float64` fails for NaN and both infinities.

### 4.7 Strings

```silica
fn has_prefix(name: string, got: string, prefix: string) -> (int64, int64, string)
fn has_suffix(name: string, got: string, suffix: string) -> (int64, int64, string)
fn has_substring(name: string, got: string, part: string) -> (int64, int64, string)
fn lacks_substring(name: string, got: string, part: string) -> (int64, int64, string)
```

They pass when `starts_with`, `ends_with`, `contains` and `not contains` (Silica §5.3.3) are true, and write `<name>: got <g>, want it to start with <p>` (`to end with`, `to contain`, `not to contain`).

### 4.8 Lists

```silica
fn equal_list_int64(name: string, got: List[int64, mem(normal)], want: List[int64, mem(normal)]) -> (int64, int64, string)
fn equal_list_float64(name: string, got: List[float64, mem(normal)], want: List[float64, mem(normal)], tolerance: float64) -> (int64, int64, string)
fn equal_list_boolean(name: string, got: List[boolean, mem(normal)], want: List[boolean, mem(normal)]) -> (int64, int64, string)
fn equal_list_atom(name: string, got: List[atom, mem(normal)], want: List[atom, mem(normal)]) -> (int64, int64, string)
fn equal_list_string(name: string, got: List[string, mem(normal)], want: List[string, mem(normal)]) -> (int64, int64, string)
```

Each passes when the lists have the same length and equal elements in the same order (`equal_list_float64` compares elements as `equal_float64` does). A failure shows both lists, up to 8 elements each (`, ...` marks the rest), then where they part:

```text
l: got [1, 2, 3], want [1, 2, 4] (first difference at index 2)
l: got [1, 2], want [1, 2, 3] (got 2 elements, want 3)
```

### 4.9 Result Pairs

```silica
fn ok_int64(name: string, got: (boolean, int64), want: int64) -> (int64, int64, string)
fn ok_float64(name: string, got: (boolean, float64), want: float64, tolerance: float64) -> (int64, int64, string)
fn ok_string(name: string, got: (boolean, string), want: string) -> (int64, int64, string)
fn refused_int64(name: string, got: (boolean, int64)) -> (int64, int64, string)
fn refused_float64(name: string, got: (boolean, float64)) -> (int64, int64, string)
fn refused_string(name: string, got: (boolean, string)) -> (int64, int64, string)
```

`ok_*` passes when the pair is `(true, want)` and writes `<name>: got (<ok>, <g>), want (true, <w>)`. `refused_*` passes when the first field is `false`, whatever the second, and writes `<name>: got (true, <g>), want a refusal (false, _)`.

```silica
test@ok_int64("divide", calc@safe_div(17, 5), 3)
test@refused_int64("divide by zero", calc@safe_div(1, 0))
```

### 4.10 Text of Values

```silica
fn text_int64(n: int64) -> string        // "-42"; the smallest int64 is exact
fn text_uint64(n: uint64) -> string      // "18446744073709551615"
fn text_float64(x: float64) -> string    // see below
fn text_boolean(b: boolean) -> string    // "true", "false"
fn text_char(c: char) -> string          // "'A'", "'\n'", "U+00E9"
fn text_atom(a: atom) -> string          // ":not_found"
fn text_string(s: string) -> string      // "\"a\\\"b\"": quoted, escaped, cut after 200 characters
```

These are the texts every failure line uses, exported for the `detail` of `check`. (Silica has no `int_to_string` yet; Silica §22, implementation status.)

- **`text_float64`** writes up to 15 significant digits, rounded, without trailing zeros, and always with a decimal point or exponent: `0.1`, `2.5`, `100.0`, `0.00001`, `1.0e-7`, `6.02214076e23`, `nan`, `inf`, `-inf`. Numbers from `1.0e-5` up to `1.0e15` are written without an exponent.
- **`text_char`** writes printable ASCII in single quotes, escaping `'` and `\`; tab, newline and carriage return as `'\t'`, `'\n'`, `'\r'`; every other character as `U+` and at least four hex digits.
- **`text_string`** writes the string in double quotes with `\"`, `\\`, `\n`, `\t`, `\r` escaped. A string longer than 200 characters is cut and followed by `...` after the closing quote.

---

## 5. Effects and Capabilities

No exported function declares an effect. `report` prints inside its own `sequence proc[device_io]`, which is why a test's `main` can call it without declaring `device_io`.

Building a list allocates, so the caller's list literals need `mem(normal)` (Silica §5.6): write them in a `sequence proc[mem(normal)]` block, as in §8. The library has no `dangerous_*` modules and links no C code.

---

## 6. Actors and Messages

None. The extension spawns no actors and sends no messages.

---

## 7. Error Handling

### 7.1 Failure Model

No function in this extension crashes the calling actor, whatever its arguments. A failed check is a value (§3.1), and `report` turns the total into `:fail`, which `silica test` reports as a failed test with its output.

### 7.2 What a Test Cannot Check Yet

A test runs the code under test in its own actor. A call that crashes (a failed `case`, a division by zero, `head` of an empty list) ends the test program, and `silica test` reports it as failing with the crash report. There is no check that expects a crash. Test fail-soft functions through their result pairs (§4.9) instead.

---

## 8. Examples

### 8.1 A Test File

`calc_test.silica`, next to `calc.silica`:

```silica
use calc;
use test;

fn arithmetic() -> (int64, int64, string) {
    sequence proc[mem(normal)]
        checks: List[(int64, int64, string), mem(normal)] <- [
            test@equal_int64("add", calc@add(2, 3), 5),
            test@ok_int64("safe_div", calc@safe_div(17, 5), 3),
            test@refused_int64("safe_div by zero", calc@safe_div(1, 0))
        ]
    produces
        pure test@group("arithmetic", checks)
    end
}

fn signs() -> (int64, int64, string) {
    sequence proc[mem(normal)]
        checks: List[(int64, int64, string), mem(normal)] <- [
            test@equal_atom("negative", calc@sign(0 - 4), :negative),
            test@equal_string("describe", calc@describe(0 - 1), "x is negative")
        ]
    produces
        pure test@group("signs", checks)
    end
}

fn main() -> atom {
    sequence proc[mem(normal)]
        groups: List[(int64, int64, string), mem(normal)] <- [arithmetic(), signs()]
    produces
        pure test@report("calc", groups)
    end
}
```

`examples/calculator/` in this repository is this project in full.

### 8.2 What a Failure Looks Like

Here the test wrongly expects `safe_div(17, 5)` to be 4:

```console
$ silica test .
FAIL calc_test.silica (exit 26, wanted 2 for :ok)
     calc: 4 passed, 1 failed
     FAIL arithmetic / safe_div: got (true, 3), want (true, 4)

0 passed, 1 failed
```

### 8.3 A Custom Check

```silica
fn is_sorted(xs: List[int64, mem(normal)]) -> boolean { ... }

test@check("sorted", is_sorted(got), "the list is out of order")
```

### 8.4 Lists in Checks

A list passed to a check is built in the same `sequence proc[mem(normal)]` as the checks, bound to a name first:

```silica
sequence proc[mem(normal)]
    want: List[string, mem(normal)] <- ["usr", "lib"];
    checks: List[(int64, int64, string), mem(normal)] <- [
        test@equal_list_string("components", path@components("usr/lib"), want)
    ]
produces
    pure test@report("path", checks)
end
```

---

## 9. Anti-Patterns (Must Not)

| Must not | Instead |
|----------|---------|
| Print from a test and return `:ok` regardless | Return `test@report(...)`: it is `:fail` when any check failed |
| Combine booleans with `and` and lose which one failed | One named check per behaviour; `report` names each failure |
| Work out `want` by calling the code under test | Write the expected value by hand |
| Nest a list literal inside a call: `test@group("g", [a, b])` | Bind it first: `gs: List[(int64, int64, string), mem(normal)] <- [a, b];` (the parser rejects the nested literal, E1069/E2005) |
| Call a list-building check outside a `sequence proc[mem(normal)]` | Build lists and checks inside one (§5) |
| Compare floats with `equal_float64(..., 0.0)` after arithmetic | Give a tolerance: `test@equal_float64("area", got, 3.14159, 1.0e-9)` |
| Pass float arithmetic or a float tuple straight into a check: `test@equal_float64("x", 0.1 + 0.2, ...)`, `test@ok_float64("p", (true, 0.5), ...)` | Bind it with its type first: `sum: float64 <- 0.1 + 0.2;` (§11) |
| Use a non-ASCII `char` literal such as `'é'` | `char_of_code(233)` (§11) |
| Name a project module `test` | Choose another name: module names must be unique in a build |
| Copy `test.silica` into a project and edit it | Install a new release; a local edit is lost on `silica install` |

---

## 10. Versioning and Compatibility

### 10.1 Version Numbers

Releases are tagged `vMAJOR.MINOR.PATCH`. Every merge into `main` releases the next patch. A release that removes or changes an export raises MAJOR; one that adds an export raises MINOR. The version of an installed copy is in `ext/test/silica.bom`.

### 10.2 Stability of Exports

Every export listed in §2 is stable within a major version: its name, arity, signature, effects, pass condition and failure line do not change. A change to a failure line is a breaking change, because tests of custom checks compare them.

### 10.3 Changelog

| Version | Change |
|---------|--------|
| 0.1.0 | First release: the `test` module (§4) |

---

## 11. Known Compiler Issues

Found with compiler 999888 while building this library. The library works around each one; tests written with it should too.

| Issue | Effect on tests | Workaround |
|-------|-----------------|------------|
| A bare float literal in an argument position is typed `float32`: `f(0.1 + 0.2)` and `f((true, 0.5))` are E2003 against a `float64` parameter | A test does not build | Bind the value with its type first: `x: float64 <- 0.1 + 0.2;` |
| A `float64` taken apart from a tuple and passed straight on to a call can arrive with the wrong value | Wrong numbers, silently | The library takes floats out of tuples only through accessor functions; test code should do the same |
| A non-ASCII `char` literal holds its UTF-8 bytes: `char_code('é')` is `0xA9C3`, not `0xE9` | `equal_char` against a literal fails | Write `char_of_code(233)` |
| `print_float64` prints infinity as `9223372036854775807.0...` | Misleading output | `test@text_float64` writes `inf` |

---

## Appendix A. Quick Reference

```silica
use test;

// results                                   §4.1
test@pass(name)  test@fail(name, reason)  test@check(name, ok, detail)
test@is_true(name, b)  test@is_false(name, b)

// combining                                 §4.2
test@all(results)  test@group(name, results)  test@report(suite, results) -> atom
test@passed(r)  test@failed(r)  test@failures(r)  test@succeeded(r)

// checks: (name, got, want)                 §4.3 - §4.9
test@equal_int64  ..._int8 _int16 _int32 _uint8 _uint16 _uint32 _uint64 _boolean _char _atom _string
test@equal_float64(name, got, want, tolerance)   test@equal_float32(...)
test@not_equal_int64 _uint64 _char _atom _string
test@less_int64 at_most_ greater_ at_least_ (name, got, bound); between_int64(name, got, lo, hi)
     (also _uint64, _float64)
test@is_nan_float64(name, x)  test@is_finite_float64(name, x)
test@has_prefix has_suffix has_substring lacks_substring (name, got, part)
test@equal_list_int64 _boolean _atom _string (name, got, want); equal_list_float64(name, got, want, tolerance)
test@ok_int64 ok_string (name, pair, want); ok_float64(name, pair, want, tolerance)
test@refused_int64 refused_float64 refused_string (name, pair)

// text of values                            §4.10
test@text_int64 text_uint64 text_float64 text_boolean text_char text_atom text_string
```

Every check returns `(int64, int64, string)` (§3.1).
