# Golang workshop wiki!

## Notes:

### Variables

- The first character of the variable name must be a **`letter`** or **`_`**. Go is a UTF-8 compliant language so variable names can contain non-English alphabets.

- `var name string = "John Doe"`

- Multiple variables can be declared in a single line:
  ```
  var firstName, lastName, age, peanutAllergy = "John", "Doe", 34, false
  ```

- Declaring multiple variables with type: 
  ```
  var (
	firstName     string    = "John"
	lastName      string    = "Doe"
	age           int8      = 34
	peanutAllergy bool      = false
	startUpTime   time.Time = time.Now()
  )
  ```

- Shorter way to declare variables without type with **`:=`**:
  ```
  Debug := false
  LogLevel := "info"
  startUpTime := time.Now()
  ```

- Declaring multiple variables with a short variable declaration in one line: 
  ```
  Debug, LogLevel, startUpTime := false, "info", time.Now()
  ```

- Type declaration of variables can be skipped. Golang will automatically assign a data type to such variables.

- Variables declared without an explicit initial value are given their **zero values**:-

  `0` for all integer types

  `0.0` for floating point numbers

  `false` for booleans

  `""` for strings

  `nil` for interfaces, slices, channels, maps, pointers and functions

- Variable `Debug bool` without an explicit initial value will be `false` (zero value) by default:

  ```var Debug bool```

- You can use `var` to define multiple variables on a single line, but when declaring the type, all the values must have the same type: 

  ```
  // all are 0 (zero values) since they aren't assigned any value and their type is the same (float32)
  var start, middle, end float32
  ```

- If an initial value is used, then each variable infers its type from the literal value so that they can differ:
  ```
  // Initial value mixed type 
  var name, left, right, top, bottom = "one", 1, 1.5, 2, 2.5 
  ```