[Go - Data Types - TutorialsPoint](https://www.tutorialspoint.com/go/go_data_types.htm)

## Numbers

Go has two distinct number types: integers, also known as whole numbers, and floating-point numbers.

### Integers
Integer types are classified in two ways, based on the following conditions:
- Whether or not they can store negative numbers
  - Types that can store negative numbers are called signed integers. Types that can't store negative numbers are called unsigned integers.
- The smallest and largest numbers they can store
  - How big and small a number each type can store is expressed by how many bytes of internal storage they have.

**`uint`** and **`int`** are either 32 or 64 bits depending on whether you compile your code for a 32-bit system or a 64-bit system. It's rare nowadays to run applications on 32-bit system, systems so most of the time they are 64 bits.

An **`int`** on a 64-bit system is not an **`int64`**. While these two types are identical, they are not the same integer type, and you can't use them together. If Go did allow this, **there would be problems when the same code gets compiled for a 32-bit machine**, so keeping them separate ensures that the code is reliable.

Picking the correct integer type to use when defining a variable is easy: use **`int`**. When writing code for an application, `int` does the job the majority of the time. Only think about using the other types when an `int` is causing a problem. **The sorts of problems you see with `int` tend to be related to memory usage**.

### Floating Point

Floats split their storage between whole numbers (everything to the left of the decimal point) and decimal numbers (everything to the right of the decimal point). How much space is used for the whole number or the decimal numbers, varies by the number being stored. For example, 9,999.9 would use more storage for the whole numbers while 9.9999 would use more storage for the decimal numbers. With `float64`'s bigger space for storage, it can store more whole numbers and/or more decimal numbers than `float32` can.

### Floating-Point Number Accuracy

`100/3` is `33.3` recurring, where the 3 after the decimal point repeats forever. If we let the computer do that it uses up all the memory, which is not very helpful. For this reason, **floating-point types have storage limits**. The **downside is that the result has a certain amount of inaccuracy**. **Your tolerance for `inaccuracy needs` and how much `storage space` you want to give to your floating-point numbers must be balanced out**.

### Overflow and Wraparound

When you try to initialize a number with a value that's too big for the type we are using, you get an **overflow** error.

`int8` = -128 to 127

`uint8` = 0 to 255

If you initialize variables of `int8` (`var a int8 = 125`) and `uint8` (`var b uint8 = 253`) types near their highest possible values and then incremented them by 1 in a loop, you will see that you end up with a negative number (`int8` -128, -127, -126...) for signed integers while the unsigned integer wraps around to `0` (`uint8` 0, 1, 2...).

You must always consider the maximum possible number for your variable and be sure to have the appropriate type to support that number.

## Strings

A rune is a type with enough storage to store a single UTF-8 multi-byte character. String literals are encoded using UTF-8. The different encodings use a different number of bytes to encode text. Legacy standards use one byte to encode a single character. UTF-8 uses up to four bytes to encode a single character. When text is in the string type, to allow for this variability, Go stores all `strings` as a `byte` collection. 

**TLDR: To be able to safely perform operations with text of any kind of encoding, `single-` or `multi-byte`, it should be converted from a `byte` collection to a `rune` collection**.

**Note:** If you don't know the encoding of the text, it's usually safe to convert it to UTF-8. Also, UTF-8 is backward-compatible with single-byte encoded text.

## Boolean

Variables declared without an explicit initial value are given their zero value. Zero value for Boolean type is **`false`**.

## `nil`

**`nil`** is not a type but a **special value** in Go. It represents an **empty value of no type**. When working with `pointers`, `maps`, and `interfaces`, we need to be sure they are not `nil`. If we try to interact with a `nil` value, our code will crash.