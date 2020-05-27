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