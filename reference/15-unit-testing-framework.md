+++
title = "15. Unit Testing Framework"
weight = 15
+++

# 15. Unit Testing Framework {#15-unit-testing-framework}


Zen C features a built-in testing framework that allows you to write unit tests directly in your source files using the `test` keyword.

#### Syntax
A `test` block contains a descriptive name and a body of code to execute. Tests do not require a `main` function to run.

```zc
import "std/io.zc"
test "unittest1" {
    println("This is an unittest");

    let a = 3;
    assert(a > 0, "a should be a positive integer");

    println("unittest1 passed.");
}
```

#### Running Tests
To run all tests in a file, use the `run` command. The compiler will automatically detect and execute all top-level `test` blocks.

```bash
zc run my_file.zc
```

#### Assertions
Use the built-in `assert(condition, message)` function to verify expectations. If the condition is false, the test will fail and print the provided message. `assert` is part of the language and needs no import.

#### Expectations
`expect_eq`, `expect_ne` and `expect_approx_eq` are functions of `std/test.zc`, like any other module: import it to use them, as in Zig and Odin. A `test` block does not import it by itself.

```zc
import "std/test.zc"

test "arithmetic" {
    expect_eq(2 + 2, 4, "two and two");
    expect_ne(2 * 3, 5, "not five");
    expect_approx_eq(0.1 + 0.2, 0.3, 0.000001, "close enough");
}
```

| Function | Signature | Checks |
| :--- | :--- | :--- |
| **expect_eq** | `expect_eq(actual: int, expected: int, msg: string)` | `actual == expected` |
| **expect_ne** | `expect_ne(actual: int, expected: int, msg: string)` | `actual != expected` |
| **expect_approx_eq** | `expect_approx_eq(actual: f64, expected: f64, epsilon: f64, msg: string)` | `actual` is within `epsilon` of `expected` |

Without the import, `zc check` reports "Undefined function 'expect_eq'". A program may define its own `expect_eq` instead.

---

## Tools

The language server, the REPL and the other tools have a page each in [Tools](https://zenc-lang-ce.github.io/docs/tools/). [Editors](https://zenc-lang-ce.github.io/docs/editors/#debugging) explains how to debug a program.
