# Android & Kotlin Development Masterclass – Full Course
* [YouTube Link](https://www.youtube.com/watch?v=blKkRoZPxLc)
---
## Table of Contents
* [Creating Your First Project](#creating-your-first-project)
* [Working with Variables and Data Types](#working-with-variables-and-data-types)
* [Operators and Operations](#operators-and-operations)
* [Control Flow](#control-flow)
* [Comparison and Logical Operators](#comparison-and-logical-operators)
* [Nullability in Kotlin](#nullability-in-kotlin)
* [Functions](#functions)

---

## Creating Your First Project

#### How to Check Updates for IntelliJ
* **Help** menu -> **Check for Updates...**

#### How to Check Updates for Kotlin
* **Tools** menu -> **Kotlin** -> **Configure Kotlin Plugin Updates**
* Or go to **File** menu -> **Settings** -> Under **Languages & Frameworks** -> **Kotlin**

#### Creating a New Kotlin File

![alt text](images/android-kotlin-dev-masterclass/2026-12-18_13-45.png)

![alt text](images/android-kotlin-dev-masterclass/2026-12-18_13-46.png)

#### Main Function

![alt text](images/android-kotlin-dev-masterclass/2026-12-18_13-59.png)

* `fun`: function
* `main`: name of the function
* `println()`: body of the function code
* **play button**: to run the code

---

## Working with Variables and Data Types
### String
* `var userName: String = "Jayson"`
    - `var`: used for assigning variables that **CAN** be replaced by a new value
    - `val`: used for assigning variables that **CANNOT** be replaced by a new value
    - Name of the variable should be in **camelCase**
    - **String**: data type
    - `= "Jayson"`: variable value
* It will also work even if you don't put the data type. Example: `var userName = "Jayson"`
* `$`: to use that variable inside quotation marks
    - Example: `println("Hello $userName")`
* `userName = "John"` to replace the value of the variable that has been declared by `var`. Note: It should be the same data type.

<br>

### Int
* used for whole numbers
* `var age: Int = 22` or `var age = 22`
* `println("Hello $userName! Your age is $age!")`
* `val integerMaxValue = Int.MAX_VALUE` to get the **maximum** value that you can put in an **integer** data type.
* `val integerMinValue = Int.MIN_VALUE` to get the **minimum** value that you can put in an **integer** data type.
```
The integer maximum value is 2147483647
The integer minimum value is -2147483648
```

#### Byte
* used for small whole numbers
* `val byteMaxValue: Byte = Byte.MAX_VALUE`
* `val byteMinValue: Byte = Byte.MIN_VALUE`
```
The byte maximum value is 127
The byte minimum value is -128
```

#### Short
* `val shortMaxValue: Short = Short.MAX_VALUE`
* `val shortMinValue: Short = Short.MIN_VALUE`
```
The short maximum value is 32767
The short minimum value is -32768
```

#### Long
* used for large whole numbers
* `val myNumber = 28L`
* `val longMaxValue: Long = Long.MAX_VALUE`
* `val longMinValue: Long = Long.MIN_VALUE`
```
The long maximum value is 9223372036854775807
The long minimum value is -9223372036854775808
```

#### Double
* the default used for numbers with decimals
* `val myNumber = 2.5`

#### Float
* also used for numbers with decimals, but it is not the default data type
* `val myNumber = 2.5F`
* `val myNumber = 2F`, Output is 2.0

<br>

### Char
* stores single character only
* use single apostrophe
* `val myCharValue: Char = 'D'` or `val myCharValue = 'D'`

<br>

### Boolean
* stores only **true** or **false** value
* `val myBooleanValue: Boolean = true` or `val myBooleanValue = true`

---

## Operators and Operations
* Simple Example:
``` kt
fun main() {
    val x = 5
    val y = 3

    println("x + y = ${x + y}") // 8
    println("x - y = ${x - y}") // 2
    println("x * y = ${x * y}") // 15
    println("x / y = ${x / y}") // 1, the default data type is Int so it not showed the decimal
    println("x % y = ${x % y}") // 2
    println("(3 + 3) * 4 = ${(3 + 3) * 4}") // 24

    // Note: If you make at least 1 Double data type variable, the default result will be Double
    val z = 2.0
    println("x / y = ${x / z}") // 2.5

    // Shortcuts for incrementing / decrementing
    var result = x + y
    result += 2
    println(result) // 10

    var a = 0
    println(a++) // 0 - it showed the value of variable "a" (0) before adding 1
    println(++a) // 2 - it added 1 to the value of variable "a" (1), that's why it now shows 2

    var b = 0
    println(--b) // -1
}
```
---

## Control Flow
* Simple Example:
``` kt
fun main() {
    val isActive = false
    if (isActive) {
        println("The condition is true.") 
    } else {
        println("The condition is false.")
    }
    // The condition is false.
}
```
* Greater than / Less than Example:
``` kt
fun main() {
    val myNumber = 5
    if (myNumber >= 4) {
        println("The number is greater than 4.") 
    } else if (myNumber > 6) {  // you can put as many "else if" as you want 
        println("The number is greater than 6.") 
    } else {
        println("The condition is false.") 
    }
    // The number is greater than 4.
}
```
---

## Comparison and Logical Operators
#### Comparison Operators
Comparison operators compare two values and return a Boolean result (true or false).

![alt text](images/android-kotlin-dev-masterclass/2026-12-19_14-00.png)

#### Logical Operators
Logical operators are used to combine or reverse conditions.
* `&&`: AND – true if both conditions are true. Example: `5 > 3 && 10 > 5`
* `||`: OR – true if at least one condition is true. Example: `5 > 3 || 10 < 5`
* `!`: NOT – reverses the Boolean result. Example: `!(5 > 3)`
* More Examples:
``` kt
fun main() {
    val age = 20
    val hasID = true

    println(age >= 18)           // true
    println(age < 18)            // false
    println(age >= 18 && hasID)  // true
    println(age < 18 || hasID)   // true
    println(!hasID)              // false
}
```
---

## Nullability in Kotlin
Nullability in Kotlin is a feature that **allows developers to handle variables that may or may not contain a value (null)**. It helps **prevent common errors**, such as `NullPointerException`, which occurs when a program tries to access something that has no value.

#### 1. Nullable and Non-nullable Variables
Kotlin has two types of variables:
* **Non-nullable**: Cannot contain a null value.
* **Nullable**: Can contain a `null` value. To declare one, add a question mark (`?`) after the data type.
* Example:
```kt
fun main() {
    var name: String = "John"
    var age: Int? = null

    println(name)
    println(age)
}
```

#### 2. Safe Call Operator (`?.`)
The safe call operator allows you to access a property or function only if the variable is not null.
```kt
val name: String? = null

println(name?.length) // null
```

#### 3. Elvis Operator (`?:`)
The Elvis operator provides a default value when a variable is null.
```kt
val name: String? = null

val result = name ?: "Unknown"

println(result) // Unknown
```

#### 4. Not-null Assertion Operator (`!!`)
The `!!` operator tells Kotlin that a **variable is not null**. However, if the value is actually null, it will cause a `NullPointerException`.
``` kt
val name: String? = "John"

println(name!!.length) // 4
```

#### Summary
* `?` – Allows a variable to contain null.

* `?.` – Safely accesses a variable that might be null.

* `?:` – Provides a default value if the variable is null.

* `!!` – Forces Kotlin to treat a value as non-null.
---

## Functions
Functions in Kotlin are **blocks of code designed to perform a specific task**. They help organize code, avoid repetition, and make programs easier to understand and maintain.

#### 1. Declaring a Function
* In Kotlin, functions are declared using the `fun` keyword, followed by the function name and parentheses.
* Example:
```kt
fun greet() {
    println("Hello, World!")
}

fun main() {
    greet()
}
// Output: Hello, World!
```

#### 2. Functions with Parameters
* Parameters allow you to pass information or values into a function.
* Example:
```kt
fun greet(name: String) {
    println("Hello, $name!")
}

fun main() {
    greet("John")
}
// Output: Hello, John!
```

#### 3. Functions with Return Values
* A function can return a result using the `return` keyword. The return type is specified after a colon (`:`).
* Example:
```kt
fun add(a: Int, b: Int): Int {
    return a + b
}

fun main() {
    val result = add(5, 3)
    println(result)
}
// Output: 8
```

#### 4. Single-Expression Functions
* Kotlin also allows shorter functions using the `=` symbol when the function contains only one expression.
* Example:
```kt
fun multiply(a: Int, b: Int) = a * b

fun main() {
    println(multiply(4, 5))
}
// Output: 20
```

#### 5. Functions with a Default Parameter
* In Kotlin, a function with a default parameter is a function that has a parameter **with an assigned default value**. This means **you can call the function without providing a value for that parameter** because Kotlin will automatically use the default value.
* Example: 
```kt
fun greet(name: String = "Guest") {
    println("Hello, $name!")
}

// How to call the function:
fun main() {
    greet()           // Output: Hello, Guest!
    greet("John")     // Output: Hello, John!
}
```

#### 6. Specifying which Parameter to Give
* In Kotlin, we can give arguments even if it's NOT in order by specifying the name of the parameter. Note: Just make sure that you have provided a default parameter.
* Example:
```kt
fun sendMessage(name: String = "User", message: String = "") {
    println("Name = $name and message = $message")
}
// You can give just the second argument
fun main() {
    sendMessage(message = "Hello!")
}
// Output: Name = User and message = Hello!
```

#### 7. Function with `vararg`
* In Kotlin, a function with `vararg` is a function that **can accept a variable number of arguments of the same data type**. This means **you can pass zero, one, or many arguments** without needing to declare a separate parameter for each one.
* Example:
```kt
fun printNames(vararg names: String) {
    for (name in names) {
        println(name)
    }
}
// How to call the function:
fun main() {
    printNames("John")
    printNames("John", "Mary", "Peter")
}
```


#### Summary
* `fun` – Used to declare a function.

* **Parameters** – Values passed into a function.

* `return` – Sends a result back from a function.

* **Return Type** – Specifies the type of value a function returns.

* **Single-expression function** – A shorter way to write simple functions.

* **Default Parameter** – Default value is assigned.

* `vararg` – Used if the number of arguments is variable.
---