# std/slice

`Slice<T>` is a lightweight, non-owning "view" into a contiguous sequence of elements. It is primarily used to provide a safe and convenient interface for working with fixed-size arrays.

## Overview

- **Non-owning**: Slices do not copy or own the underlying data; they merely point to it.
- **Iteration**: `for x in s` visits the elements by index, with no import; `for x in &s` gives the address of each. `iterator()` is for code that walks a slice by hand.
- **Automatic Conversion**: A fixed-size array or an array literal is viewed as a slice wherever one is expected: `let s: [int] = [1, 2, 3];`, `sum(arr)`, `sum([1, 2])`, a struct field. Iterating over a fixed-size array works the same way.
- **Safe Access**: `s[i]` gives the element, with a bounds check; `get()` and `at()` return `Option<T>`.
- **Not a Return Value for Stack Data**: A function that returns a slice cannot return an array literal or a local array: their elements live on the function's stack, which is gone after the return. Return a fixed-size array or a `Vec<T>` instead.

## Usage

```zc
import "std/slice.zc"
import "std/io.zc"

fn main() {
    let arr: int[5] = [10, 20, 30, 40, 50];
    
    // Explicit slice creation
    let s = Slice<int>::from_array(arr, 5);
    
    // Direct iteration over the slice
    for val in s {
        println(f"{val}");
    }
    
    // Directly iterating over the array (no import needed)
    for val in arr {
        println(f"{val}");
    }
}
```

## Struct Definition

`Slice<T>` is built into the compiler: `[T]` and `T[]` are the same type (`[int]` is `Slice<int>`). `std/slice.zc` adds the methods below.

```zc
struct Slice<T> {
    data: T*;
    len: usize;
}
```

## Methods

### Construction

| Method | Signature | Description |
| :--- | :--- | :--- |
| **from_array** | `Slice<T>::from_array(ptr: T*, len: usize) -> Slice<T>` | Creates a slice view over an array pointer. |
| **new** | `Slice<T>::new(data: T*, len: usize) -> Slice<T>` | Alias for `from_array`. |

### Iteration

| Method | Signature | Description |
| :--- | :--- | :--- |
| **iterator** | `iterator(self) -> SliceIter<T>` | Returns an iterator over the elements; a `for-in` loop does not use it. |

### Access & Query

| Method | Signature | Description |
| :--- | :--- | :--- |
| **length** | `length(self) -> usize` | Returns the number of elements in the slice. |
| **is_empty** | `is_empty(self) -> bool` | Returns `true` if the slice contains no elements. |
| **get** | `get(self, idx: usize) -> Option<T>` | Returns the element at `idx`, or `None` if out of bounds. |
| **at** | `at(self, idx: usize) -> Option<T>` | Alias for `get`. |

## Notes

- **Auto-import**: `std/slice.zc` is automatically imported by the compiler when performing `for-in` iteration on fixed-size arrays and slices.
- **Safety**: While `data` is a raw pointer, the `Slice` struct encourages using the length-aware `get()` method for safe access.
