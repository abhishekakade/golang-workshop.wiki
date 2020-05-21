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

- **Zero Values:** Variables declared without an explicit initial value are given their **zero values**:-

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

### Operators

- **Arithmetic operators**
  Used for math-related tasks such as addition, subtraction, and multiplication.

- **Comparison operators**
  Used to compare two values; for example, are they are equal, not equal, less than, or greater than each other. **`==, !=, <, <=, >, >=`**.

- **Logical operators**
  Used with Boolean values to see whether they are both true, only one is true, or whether a `bool` is false. **`&&, ||, !`**.

- **Address operators**
  These are used to work with pointers.

- **Receive operators**
  Used when working with Go channels.

### Values versus Pointers

With values such as int, bool, and string, when you pass them to a function, Go makes a copy of the value, and it's the copy that's used in the function. This copying means that a change that's made to the value in the function doesn't affect the value that you used when calling the function.

Passing values by copying tends to end up with code that has fewer bugs. With this method of passing values, Go can use its simple memory management system called the stack. The downside is that copying uses up more and more memory as values get passed from function to function. In real-world code, functions tend to be small, and values get passed to lots of functions, so copying by value can sometimes end up using much more memory than is needed.

There is an alternative to copying that uses less memory. Instead of passing a value, we create something called a pointer and then pass that to functions. A pointer is not a value itself, and you can't do anything useful with a pointer other than getting a value using it. You can think of a pointer as directions to a value you want, and to get to the value, you must follow the directions. If you use a pointer, Go won't make a copy of the value when passing a pointer to a function.

When creating a pointer to a value, Go can't manage the value's memory using the stack. This is because the stack relies on simple scope logic to know when it can reclaim the memory that's used by a value, and having a pointer to a variable means these rules don't work. Instead, Go puts the value on the heap. The heap allows the value to exist until no part of your software has a pointer to it anymore. Go reclaims these values in what it calls its garbage collection process. This garbage collection happens periodically in the background, and you don't need to worry about it.

Having a pointer to a value means that a value is put on the heap, but that's not the only reason that happens. Working out whether a value needs to be put on the heap is called escape analysis. There are times when a value with no pointers is put on the heap, and it's not always clear why.

You have no direct control over whether a value is put on the stack or the heap. Memory management is not part of Go's language specification. Memory management is considered an internal implementation detail. This means it could be changed at any time, and that what we've spoken about are only general guidelines and not fixed rules and could change at a later date.

While the benefits of using a pointer over a value that gets passed to lots of functions are clear for memory usage, it's not so clear for CPU usage. When a value gets copied, Go needs CPU cycles to get that memory and then release it later. Using a pointer avoids this CPU usage when passing it to a function. On the other hand, having a value on the heap means that it then needs to be managed by the complex garbage collection process. This process can become a CPU bottleneck in certain situations, for example, if there are lots of values on the heap. When this happens, the garbage collector has to do lots of checking, which uses up CPU cycles. There is no correct answer here, and the best approach is the classic performance optimization one. First, don't prematurely optimize. When you do have a performance problem, measure before you make a change, and then measure after you've made a change.

Beyond performance, you can use pointers to change your code's design. Sometimes, using pointers allows a cleaner interface and simplifies your code. For example, if you need to know whether a value is present or not, a non-pointer value always has at least its zero value, which could be valid in your logic. You can use a pointer to allow for an **is not set** state as well as holding a value. This is because pointers, as well as holding the address to a value, can also be `nil`, which means there is no value. In Go, `nil` is a special type that represents something not having a value.

The ability for a pointer to be `nil` also means that it's possible to get the value of a pointer when it doesn't have a value associated with it, which means you'll get a runtime error. To prevent runtime errors, you can compare a pointer to `nil` before trying to get its value. This looks like `<pointer> != nil`. You can compare pointers with other pointers of the same type, but they only result in true if you are comparing a pointer to itself. No comparison of the associated values gets made.

It's possible to create a pointer from some types without a temporary variable. Example - **`time struct`**.

- **Stack:** With values such as `int`, `bool`, and `string`, when you pass them to a function, Go makes a copy of the value, and it's the copy that's used in the function. This copying means that a change that's made to the value in the function doesn't affect the value that you used when calling the function. Passing values by copying tends to end up with code that has fewer bugs. With this method of passing values, Go can use its simple memory management system called the **`stack`**. 
  - **Disadvantages:** The downside is that **copying uses up more and more memory** as values get passed from function to function. In real-world code, functions tend to be small, and values get passed to lots of functions, so copying by value can sometimes end up using much more memory than is needed.

- **Heap:** There is an alternative to copying that uses less memory. Instead of passing a value, we create something called a pointer and then pass that to functions. A pointer is not a value itself, and you can't do anything useful with a pointer other than getting a value using it. You can think of a pointer as directions to a value you want, and to get to the value, you must follow the directions. If you use a pointer, Go won't make a copy of the value when passing a pointer to a function. When creating a pointer to a value, Go can't manage the value's memory using the stack. This is because the **stack relies on simple scope logic to know when it can reclaim the memory that's used by a value, and having a pointer to a variable means these rules don't work**. Instead, Go puts the value on the heap. **The heap allows the value to exist until no part of your software has a pointer to it anymore**. Go reclaims these values in what it calls its garbage collection process. This garbage collection happens periodically in the background, and you don't need to worry about it. Having a pointer to a value means that a value is put on the heap, but that's not the only reason that happens. **Working out whether a value needs to be put on the heap is called escape analysis**. 

#### Getting a Pointer
To get a pointer, you have a few options. You can declare a variable as being a pointer type using a **`var`** statement. You can do this by adding an **`*`** at the front of most types. This notation looks like **`var <name> *<type>`**. The initial value of a variable that uses this method is **`nil`**. You can use the built-in **`new`** function for this. This function is intended to be used to get some memory for a type and return a pointer to that address. The notation looks like **`<name> := new(<type>)`**. The new function can be used with **`var`** too. You can also get a pointer from an existing variable using **`&`**. This looks like **`<var1> := &<var2>`**. 

#### Getting a Value from a Pointer
When we printed out the pointer variables for the **`int`** pointers to the console, we either got **`nil`** or saw a **memory address**. To get to the value a pointer is associated with, you **dereference** the value using **`*`** in front of the variable name. This looks like **`fmt.Println(*<val>)`**.

Dereferencing a zero or **`nil`** pointer is a common bug in Go software as the compiler can't warn you about it, and it happens when the app is running. Therefore, it's always best practice to check that a pointer is not **`nil`** before dereferencing it unless you are certain it's not **`nil`**.

You don't always need to dereference; for example, when a property or function is on a **`struct`**. Don't worry too much about when you shouldn't be dereferencing as Go gives you clear errors regarding when you can and can't dereference a value.

