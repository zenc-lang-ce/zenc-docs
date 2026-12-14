# std/prelude

`std/prelude.zc` declares the traits the compiler gives a meaning to. Every program reads it once, before its own code, so they need no import.

## Traits

| Trait | Method | Signature | Description |
| :--- | :--- | :--- | :--- |
| **Drop** | **drop** | `drop(self)` | Destructor, called when the value goes out of scope. |
| **Clone** | **clone** | `clone(self) -> Self` | Creates a deep copy of the value. |
| **Copy** | *(Marker)* | N/A | The type is copied implicitly instead of moved. |

## Usage

```zc
struct Handle {
    id: int;
}

impl Drop for Handle {
    fn drop(self) {
        // release the resource
    }
}

struct Point {
    x: int;
    y: int;
}

impl Copy for Point {}
```

The prelude holds only these traits. `Box<T>` and the allocation functions are in [`std/mem`](./mem.md), which needs `import "std/mem.zc"`.
