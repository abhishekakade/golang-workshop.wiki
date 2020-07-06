## Control Flow

- **`if/else if/else`**
- **`for loop`**
- **`switch case`**
- **`range`** - Use **`range`** for **`map`** as **`map`** doesn't necessarily have a number as the `index` or `key`.

## Functions

- Functions

```
func square(n int)(int) {
  return n*n
}
```

- Variadic Functions
Functions that take any number of arguments of same type are called variadic functions. For example, `fmt.Println(a, b, c, d, )`.
```
func main(){
 sliceOfInts := []int{1, 2, 3, 4, 5, 6, 7}
 fmt.Println(sum(sliceOfInts...))
}
```

## `for` loop

**Note:** Using **`len`** (`array.len()`) in a loop- In other languages, it's not efficient to count the number of elements on each iteration of a loop. In Go, it's okay. The Go runtime tracks the length of the array internally, so it doesn't count the items when you call **`len`**. This feature is also true for the other collection types, that is, `slice` and `map`.