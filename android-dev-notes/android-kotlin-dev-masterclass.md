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
* [Loops and Control Keywords](#loops-and-control-keywords)
* [Arrays](#arrays)
* [Object-Oriented Programming (OOP)](#object-oriented-programming-oop)
* [Advanced OOP](#advanced-oop)
* [Collections & Operations](#collections--operations)
* [Generics](#generics)
* [Language Features](#language-features)
* [Functional Programming](#functional-programming)
* [Concurrency & Coroutines](#concurrency--coroutines)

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

## Loops and Control Keywords
In Kotlin, **loops** are used to repeatedly execute a block of code as long as a certain condition is met or while going through a collection of items. Meanwhile, **control keywords** help manage how loops behave.

### Loops in Kotlin
#### 1. For Loop
* A `for` loop is used to iterate over a **range, array, list, or other collection of items**.
* Example:
```kt
fun main() {
    for (i in 1..5) {
        println(i)
    }
}
```
* Output:
```
1
2
3
4
5
```
* Other formats:
```kt
// This will give you numbers 1 to 9 only
for (i in 1 until 10) {
println(i)
}

// This will give you numbers from highest to lowest - 10, 9, 8, 7, 6, 5, 4, 3, 2, 1
for (i in 10 downTo 1) {
println(i)
}

// This will provide numbers every 2 steps - 1, 3, 5, 7, 9
for (i in 10 downTo 1 step 2) {
println(i)
}
```

#### 2. While Loop
* A `while` loop repeatedly executes code as long as its condition is **true**.
* Example:
```kt
fun main() {
    var number = 1

    while (number <= 5) {
        println(number)
        number++
    }
}
```
* Output:
```
1
2
3
4
5
```
#### 3. Do-While Loop
* A `do-while` loop is similar to a while loop, but it **executes the code at least once** before checking the condition.
* Example:
```kt
fun main() {
    var number = 1

    do {
        println(number)
        number++
    } while (number <= 5)
}
```
* Output:
```
1
2
3
4
5
```

<br>

### Control Keywords in Kotlin
Control keywords allow you to **change the normal flow of a loop** or program.
#### 1. Break
* The `break` keyword **immediately stops a loop, even if the loop condition is still true**.
* Example:
```kt
fun main() {
    for (i in 1..5) {
        if (i == 3) {
            break
        }
        println(i)
    }
}
```
* Output:
```
1
2
```
* Explanation:
    - When i reaches 3, `break` stops the loop completely. Numbers 3, 4, and 5 are not printed.

#### 2. Continue
* The `continue` keyword **skips the current iteration and moves to the next one**.
* Example:
```kt
fun main() {
    for (i in 1..5) {
        if (i == 3) {
            continue
        }
        println(i)
    }
}
```
* Output:
```
1
2
4
5
```
* Explanation:
    - When i equals 3, `continue` skips that iteration. The loop continues with the next number.

#### 3. Return
* The `return` keyword **exits a function and can optionally send a value back** to the code that called it.
* Example:
```kt
fun checkNumber(): Int {
    return 10
}

fun main() {
    val result = checkNumber()
    println(result)
}
```
* Output:
```
10
```
* Explanation:
    - return 10 ends the checkNumber() function.
    - It sends the value 10 back to the caller.
    - The value is stored in result and printed.

### Quick Summary

![alt text](images/android-kotlin-dev-masterclass/2026-12-20_13-26.png)

### Simple Real-Life Example
Imagine you are counting students in a classroom:
* **For loop**: Count students from 1 to 10.
* **While loop**: Continue counting while there are still students.
* **Do-while loop**: Count at least one student before checking if there are more.
* **Break**: Stop counting when you reach student number 5.
* **Continue**: Skip a student who is absent.
* **Return**: Finish the counting function and return the total number of students.

---

## Arrays
In Kotlin, an **Array** is a collection of elements that **stores multiple values in a single variable** instead of creating separate variables for each value.

Arrays are useful when you want to **store and manage related data**, such as student names, ages, grades, or numbers.

#### 1. Creating an Array
* You can create an array in Kotlin using the `arrayOf()` function.
* Example:
```kt
fun main() {
    val numbers = arrayOf(10, 20, 30, 40, 50)

    println(numbers.contentToString())
}
```
* Output:
```
[10, 20, 30, 40, 50]
```
* Explanation:
    - `val` declares a variable.
    - `numbers` is the name of the array.
    - `arrayOf()` creates an array containing multiple values.
    - `contentToString()` displays all array elements in a readable format.

#### 2. Accessing Array Elements
* You can access individual elements using their **index**.
* An index represents the position of an element in an array. In Kotlin, **array indexing starts at 0**, not 1.
* Example:
```kt
fun main() {
    val fruits = arrayOf("Apple", "Banana", "Mango")

    println(fruits[0])
    println(fruits[1])
    println(fruits[2])
}
```
* Output:
```
Apple
Banana
Mango
```
#### 3. Modifying Array Elements
* You can change an array element by assigning a new value to its index.
* Example:
```kt
fun main() {
    val colors = arrayOf("Red", "Blue", "Green")

    colors[1] = "Yellow"

    println(colors.contentToString())
}
```
* Output:
```
[Red, Yellow, Green]
```
* **Note**: Even though the array is declared using `val`, its elements can still be modified. However, **the array variable itself cannot be reassigned**.

#### 4. Getting the Size of an Array
* You can use the `.size` property to determine how many elements an array contains.
* Example:
```kt
fun main() {
    val animals = arrayOf("Dog", "Cat", "Bird", "Fish")

    println("Number of animals: ${animals.size}")
}
```
* Output:
```
Number of animals: 4
```
#### 5. Looping Through an Array
* You can use a `for` loop to display all the elements of an array without accessing each index manually.
* Example:
```kt
fun main() {
    val names = arrayOf("John", "Anna", "Mark")

    for (name in names) {
        println(name)
    }
}
```
* Output:
```
John
Anna
Mark
```
* If you want to see only a certain data type using loop:
```kt
fun main() {
    val mixedElements = arrayOf(4,5,6,7,4,"Name 1",'a')

    for (i in mixedElements) {
        if (i is Char) {
            print(i)
        }
    }
}
```
* Output:
```
a
```

#### 6. Different Types of Arrays in Kotlin
* Kotlin supports arrays for different data types.

![alt text](images/android-kotlin-dev-masterclass/2026-12-20_14-50.png)

* You can also use `arrayOf()` for different object types, provided the **elements have a compatible inferred type**.

---

## Object-Oriented Programming (OOP)
Object-Oriented Programming (OOP) is a programming approach that **organizes code around objects** rather than just functions and instructions.

### Classes and Objects
#### 1. Class
* A class is a **blueprint or template** for creating objects.
```kt
class Student {
    var name = "John"
    var age = 20
}
```

#### 2. Object
* An object is an **actual instance of a class**.
```kt
fun main() {
    val student1 = Student()

    println(student1.name)
    println(student1.age)
}
```
* Output:
```
John
20
```
* Think of it this way:
    - **Class** = Blueprint of a house.
    - **Object** = Actual house built using that blueprint.

#### An object represents something that has:
* **Properties** – what an object has (data or characteristics).
* **Methods** – what an object can do (actions or behaviors).
* Example: a Car has properties such as its brand, color, and speed. It also has methods such as drive(), brake(), and stop().
```kt
// Create a Class with Properties using Constructor
class Car (var brand: String, var color: String, var speed: Int) {
    // Create its Methods using Functions
    fun drive() {
        println("You're driving the car.")
    }

    fun brake() {
        println("You used the brake of the car.")
    }

    fun stop() {
        println("You stopped the car.")
    }
}

// Create a new variable to create an object with its specific properties
val car1 = Car("Toyota", "Blue", 120)
// To use its method
car1.drive()
```
<br>

### Class Initialization
Kotlin separates object construction into headers, property declarations, and initializer blocks:

#### 1. Primary constructor
* **Defined directly in the class header**. Prefixing parameters with val or var automatically creates and initializes class properties. Also used on the example above (Car class).
* Example:
```kt
class Student(val name: String, val age: Int)

fun main() {
    val student = Student("John", 20)

    println(student.name)
    println(student.age)
}
```
* Output:
```
John
20
```
* Explanation:
    - `Student` is the class.
    - `name` and `age` are constructor parameters.
    - `Student("John", 20)` creates an object and initializes its properties.
    - `val` makes these properties read-only after initialization.

#### 2. Secondary constructors
* A Secondary Constructor allows us to **provide additional ways to create and initialize objects**.
* It is declared using the `constructor` keyword.
* Example:
```kt
class Student {
    var name: String
    var age: Int

    constructor(name: String, age: Int) {
        this.name = name
        this.age = age
    }
}

fun main() {
    val student = Student("Maria", 21)

    println(student.name)
    println(student.age)
}
```
* Output:
```
Maria
21
```
* Explanation:
    - `constructor()` defines the secondary constructor.
    - `this.name` refers to the class property.
    - `this.age` refers to the class property.
    - The constructor assigns the values passed when creating the object.


#### 3. Initializer blocks (`init`)
* An `init` block contains code that **runs automatically when an object is created**.
* It is commonly used to perform additional initialization tasks.
* Example:
```kt
class Student(val name: String, val age: Int) {

    init {
        println("Student object created!")
        println("Name: $name")
        println("Age: $age")
    }
}

fun main() {
    val student = Student("Alex", 22)
}
```
* Output:
```
Student object created!
Name: Alex
Age: 22
```
* Explanation:
    - `init` contains initialization code.
    - It executes automatically when the object is created.
    - It can access the primary constructor parameters.

#### 4. Property Initializers
* A Property Initializer **assigns a default value** directly when declaring a property inside a class.
* Example:
```kt
class Car {
    val brand = "Toyota"
    var color = "Red"
    var speed = 0
}

fun main() {
    val myCar = Car()

    println(myCar.brand)
    println(myCar.color)
    println(myCar.speed)
}
```
* Output:
```
Toyota
Red
0
```
* Explanation:
    - `brand` is initialized with "Toyota".
    - `color` is initialized with "Red".
    - `speed` is initialized with 0.
    - These values are assigned automatically when the object is created.

#### 5. Order of Class Initialization
When an object is created, Kotlin generally executes:
1. Primary constructor parameters.
2. Property initializers and init blocks, in the order they appear in the class body.
3. Secondary constructor body, if a secondary constructor is used.

#### 6. `lateinit`
* It allows you to **declare a variable without immediately assigning a value** to it. You can assign the value later, before using it.
* In simple terms, instead of initializing a variable when declaring it, you tell Kotlin: "I will initialize this variable later."
* Example:
```kt
// Without lateinit:
class Student {
    var name: String = "John"
}

// With lateinit:
class Student {
    lateinit var name: String
}

fun main() {
    val student = Student()

    student.name = "John"

    println(student.name)
}
```
* Output:
```
John
```
* Important Rules of `lateinit`:
    - It only works with `var`, not `val`.
    - It only works with n**on-nullable properties**.
    - It **cannot** be used with primitive types such as Int, Double, and Boolean.
    - You must initialize the variable before accessing it.

<br>

### Special Classes & Object Declarations

#### 1. Nested & Inner Classes
* Kotlin allows you to **declare a class inside another class**. This is called a nested class. There are two types:
* **A. Nested Class**
    - A class declared inside another class.
    - It **cannot directly access** the properties or functions of the outer class.
    - It behaves like a separate class.
    - Example:
    ```kt
    class Outer {
        private val message = "Hello!"

        class Nested {
            fun display() {
                println("This is a nested class")
            }
        }
    }

    fun main() {
        val obj = Outer.Nested()
        obj.display()
    }
    ```
    - Output:
    ```
    This is a nested class
    ```
* **B. Inner Class**
    - A class declared inside another class using the `inner` keyword.
    - It **can access** the properties and functions of the outer class.
    - It needs an instance of the outer class to be created.
    - Example:
    ```kt
    class Outer {
        private val message = "Hello from Outer!"

        inner class Inner {
            fun display() {
                println(message)
            }
        }
    }

    fun main() {
        val obj = Outer().Inner()
        obj.display()
    }
    ```
    - Output:
    ```
    Hello from Outer!
    ```

#### 2. Enum Classes
- An enum class **is used when you have a fixed set of possible values**, preventing invalid values from being used.
- It is useful for representing things like **days, months, colors, or directions**.
- Example:
```kt
enum class Day {
    MONDAY,
    TUESDAY,
    WEDNESDAY,
    THURSDAY,
    FRIDAY,
    SATURDAY,
    SUNDAY
}

fun main() {
    val today = Day.MONDAY

    println(today)
}
```
* Output:
```
MONDAY
```
* You can also use **enum values** in a `when` expression. Example:
```kt
enum class TrafficLight {
    RED, YELLOW, GREEN
}

fun main() {
    val light = TrafficLight.RED

    when (light) {
        TrafficLight.RED -> println("Stop")
        TrafficLight.YELLOW -> println("Slow down")
        TrafficLight.GREEN -> println("Go")
    }
}
```
* Output:
```
Stop
```

#### 3. Singletons
- A singleton is a class that has **only one shared instance throughout the application**.
- In Kotlin, you can create a singleton using the `object` keyword.
- You don't need to create an instance using a constructor.
- Example:
```kt
object Database {
    fun connect() {
        println("Connected to database!")
    }
}

fun main() {
    Database.connect()
    Database.connect()
}
```
* Output:
```
Connected to database!
Connected to database!
```
* Notice that we accessed `Database` directly **without creating an object** using `Database()`.

#### 4. Companion Objects
* A companion object **allows you to define properties and functions inside a class that can be accessed using the class name without creating an instance**.
* It is similar to using static members in Java, although Kotlin companion objects are actual objects.
* Example: 
```kt
class Student {
    companion object {
        val school = "ABC University"

        fun displaySchool() {
            println(school)
        }
    }
}

fun main() {
    println(Student.school)

    Student.displaySchool()
}
```
* Output:
```
ABC University
ABC University
```
* You can also use companion objects to create instances of a class.
```kt
class Student(val name: String) {
    companion object {
        fun createStudent(): Student {
            return Student("John")
        }
    }
}

fun main() {
    val student = Student.createStudent()

    println(student.name)
}
```
* Output:
```
John
```
* **Remember:** A companion object is useful for factory functions, shared constants, and functions that belong conceptually to a class rather than an individual instance.

#### 5. Lazy Initialization
* Lazy initialization means that a **variable is initialized only when it is accessed for the first time**.
* In Kotlin, you can use the by `lazy` keyword.
* This helps **avoid creating or calculating something until it is actually needed**.
* Example:
```kt
fun main() {
    val message by lazy {
        println("Initializing message...")
        "Hello, Kotlin!"
    }

    println("Program started")

    println(message)
    println(message)
}
```
* Output:
```
Program started
Initializing message...
Hello, Kotlin!
Hello, Kotlin!
```
* Explanation:
    - When `message` is declared, it is not initialized immediately.
    - The program prints `"Program started"`.
    - When `message` is accessed for the first time, its initialization code runs.
    - The result is stored.
    - When `message` is accessed again, the stored result is reused.

#### Summary

![alt text](images/android-kotlin-dev-masterclass/2026-12-22_13-04.png)

---

## Advanced OOP
Advanced OOP concepts help make your code more reusable, organized, flexible, and easier to maintain.

### Inheritance
* Inheritance **allows one class to inherit properties and functions from another class**.
    - Parent class – The class being inherited.
    - Child class – The class that inherits from the parent.
    - Kotlin uses the `open` keyword to allow a class to be inherited.
* Example:
```kt
open class Animal {
    fun eat() {
        println("Animal is eating")
    }
}

class Dog : Animal() {
    fun bark() {
        println("Dog is barking")
    }
}

fun main() {
    val dog = Dog()

    dog.eat()
    dog.bark()
}
```
* Output:
```
Animal is eating
Dog is barking
```
* Explanation: The `Dog` class inherits the `eat()` function from `Animal`. Therefore, the dog can use both `eat()` and `bark()`.
* Remember: Inheritance promotes code reusability.

### Interfaces
* An interface is **like a contract that tells a class what functions or properties it must provide**.
* It is useful when different classes need to perform the **same actions but have different implementations**.
* Example: Imagine a payment system where customers can pay using cash or GCash.
```kt
interface Payment {
    fun pay(amount: Double)
}

class CashPayment : Payment {
    override fun pay(amount: Double) {
        println("Paid ₱$amount using Cash")
    }
}

class GCashPayment : Payment {
    override fun pay(amount: Double) {
        println("Paid ₱$amount using GCash")
    }
}

fun main() {
    val cash = CashPayment()
    val gcash = GCashPayment()

    cash.pay(500.0)
    gcash.pay(1000.0)
}
```
* Output:
```
Paid ₱500.0 using Cash
Paid ₱1000.0 using GCash
```
* Explanation: Both classes implement the `Payment` interface, but each provides its own way of processing payments.

* Remember: Interfaces allow different classes to follow the same rules while having different behaviors.

### Sealed Class
* A sealed class is a **class that restricts which classes can inherit from it**.
* It is useful when you want to represent a limited number of possible states or outcomes.
* Example: Imagine a login system with three possible results.
```kt
sealed class LoginResult {
    data object Success : LoginResult()
    data class Error(val message: String) : LoginResult()
    data object Loading : LoginResult()
}

fun checkLogin(result: LoginResult) {
    when (result) {
        is LoginResult.Success ->
            println("Login successful!")

        is LoginResult.Error ->
            println(result.message)

        is LoginResult.Loading ->
            println("Please wait...")
    }
}

fun main() {
    checkLogin(LoginResult.Success)
    checkLogin(LoginResult.Error("Wrong password"))
    checkLogin(LoginResult.Loading)
}
```
* Output:
```
Login successful!
Wrong password
Please wait...
```
* Explanation: The `LoginResult` sealed class only allows the defined types of results. The `when` expression can check all possible cases.

* Remember: Sealed classes are useful for **managing limited and predictable outcomes**.

### Abstract Classes
* An abstract class is a class that **cannot be directly instantiated** (you cannot create an object from it).
* It serves as a **blueprint for other classes**.
* An abstract class can contain:
    - Abstract functions (functions without implementation).
    - Regular functions (functions with implementation).
    - Properties.
* Example:
```kt
abstract class Vehicle {
    abstract fun start()

    fun stop() {
        println("Vehicle stopped")
    }
}

class Car : Vehicle() {
    override fun start() {
        println("Car started")
    }
}

fun main() {
    val car = Car()

    car.start()
    car.stop()
}
```
* Output:
```
Car started
Vehicle stopped
```
* Explanation: The `Vehicle` class requires its child classes to implement `start()`. However, the `stop()` function is already implemented and can be inherited.

* Remember: Abstract classes **provide a common foundation for related classes**.

### Data Class
* A data class is a special Kotlin class **designed to store data**.
* Kotlin automatically generates useful functions such as:
    - `toString()` – Displays the object's information.
    - `equals()` – Compares objects based on their properties.
    - `copy()` – Creates a copy of an object.
    - `componentN()` – Allows destructuring.
* Example:
```kt
data class Student(
    val name: String,
    val age: Int
)

fun main() {
    val student1 = Student("John", 20)

    println(student1)

    val student2 = student1.copy(age = 21)

    println(student2)
}
```
* Output:
```
Student(name=John, age=20)
Student(name=John, age=21)
```
* Explanation: Instead of manually creating functions to display or copy student information, Kotlin **automatically provides them**.

* Remember: Use data classes when your **main purpose is to store information**.

### Object Expression
* An object expression allows you to **create an anonymous object without declaring a separate named class**.
* It is useful when you need a **quick, one-time implementation of an interface or abstract class**.
* Example:
```kt
interface Greeting {
    fun sayHello()
}

fun main() {

    val person = object : Greeting {
        override fun sayHello() {
            println("Hello! Welcome to Kotlin!")
        }
    }

    person.sayHello()
}
```
* Output:
```
Hello! Welcome to Kotlin!
```
* Explanation: Instead of creating a separate class that implements `Greeting`, we directly create an object using `object : Greeting`.

* Remember: Object expressions are useful for creating one-time objects without declaring a separate class.

### Delegation
* Delegation is a programming technique where **one class passes the responsibility of performing certain tasks to another object**.
* It is like **Inheritance** but you can inherit multiple classes.
* In Kotlin, delegation can be done using the `by` keyword.
* Example:
```kt
interface Printer {
    fun printMessage()
}

class RealPrinter : Printer {
    override fun printMessage() {
        println("Printing a document...")
    }
}

class OfficePrinter(
    private val printer: Printer
) : Printer by printer

fun main() {
    val realPrinter = RealPrinter()

    val officePrinter = OfficePrinter(realPrinter)

    officePrinter.printMessage()
}
```
* Output:
```
Printing a document...
```
* Explanation: The `OfficePrinter` class delegates the implementation of `Printer` to the `RealPrinter` object. Instead of writing the `printMessage()` function again, Kotlin automatically forwards the call to the delegated object.

* Remember: Delegation **promotes code reuse and avoids unnecessary code duplication**.

### Quick Review: Differences Between the Concepts

![alt text](images/android-kotlin-dev-masterclass/2026-12-22_15-38.png)

### Important Differences to Remember

![alt text](images/android-kotlin-dev-masterclass/2026-12-22_15-39.png)

---

## Collections & Operations
Kotlin collections allow you to store, organize, access, and manipulate groups of data. Kotlin provides **three main collection types: List, Set, and Map**, along with many useful operations.

### List, Set, and Map
* These are the three basic collection types in Kotlin.

#### A. List
* A List is an **ordered** collection that **allows duplicate** elements.
```kt
val fruits = listOf("Apple", "Banana", "Mango", "Apple")

println(fruits[0]) // Apple
println(fruits)    // [Apple, Banana, Mango, Apple]
```
- **Maintains insertion order**.
- **Allows duplicate** values.
- Access elements using an **index**.
- You can use `mutableListOf()` if you want to add, remove, or modify elements.
```kt
val fruits = mutableListOf("Apple", "Banana")
fruits.add("Mango")
println(fruits) // [Apple, Banana, Mango]
```

#### B. Set
* A Set is a collection that **stores unique elements only**. It does not allow duplicates.
```kt
val numbers = setOf(1, 2, 3, 2, 1)

println(numbers) // [1, 2, 3]
```
- Does **NOT allow duplicate** values.
- `setOf()` **preserves insertion order** in its iteration.
- You can use `mutableSetOf()` if you want to add, remove, or modify elements.

#### C. Map
* A Map stores data in **key-value pairs**. Each key must be unique.
```kt
val student = mapOf(
    "name" to "John",
    "age" to 20,
    "course" to "IT"
)

println(student["name"]) // John
println(student["age"])  // 20
```
- Stores information as **key-value pairs**.
- **Keys must be unique**.
- **Values can be duplicated**.
- **Access values using their keys**.
- You can use `mutableMapOf()` if you want to add, remove, or modify key pairs.

<br>

### Flatten
* Flatten **converts a collection of collections into a single collection**.
* In simple terms, it removes the nested structure.
```kt
val numbers = listOf(
    listOf(1, 2),
    listOf(3, 4),
    listOf(5, 6)
)

val result = numbers.flatten()

println(result)
// [1, 2, 3, 4, 5, 6]
```

<br>

### String Representation
* Kotlin provides functions to **convert collections into readable strings**.
* Two commonly used functions are `joinToString()` and `toString()`.

#### A. `toString()`
* Converts a collection into its string representation.
```kt
val fruits = listOf("Apple", "Banana", "Mango")

println(fruits.toString())

// [Apple, Banana, Mango]
```

#### B. `joinToString()`
* Allows you to **customize how collection elements are displayed**.
```kt
val fruits = listOf("Apple", "Banana", "Mango")

println(fruits.joinToString())

// Apple, Banana, Mango
```
* You can customize the separator:
```kt
println(fruits.joinToString(" | "))

// Apple | Banana | Mango
```
* You can also **add a prefix and suffix**:
```kt
println(fruits.joinToString(
    separator = ", ",
    prefix = "[",
    postfix = "]"
))

// [Apple, Banana, Mango]
```
* **Remember:** `toString()` uses the default representation, while `joinToString()` lets you customize the output.

<br>

### Filtering
* Filtering means **selecting only the elements that satisfy a specific condition**.
* The most common function is `filter()`.
```kt
val numbers = listOf(1, 2, 3, 4, 5, 6)

val evenNumbers = numbers.filter {
    it % 2 == 0
}

println(evenNumbers)

// [2, 4, 6]
```
* Explanation:
    - `it` represents the current element.
    - `%` is the modulo operator (returns the remainder).
    - `it % 2 == 0` checks whether a number is even.

* Other useful filtering functions:

![alt text](images/android-kotlin-dev-masterclass/2026-12-23_15-19.png)

* Examples:
```kt
val numbers = listOf(1, 2, 3, 4, 5)

println(numbers.filterNot { it > 3 })
// [1, 2, 3]

val names = listOf("John", null, "Anna")

println(names.filterNotNull())
// [John, Anna]
```

<br>

### Plus (+) and Minus (-) Operators
Kotlin allows you to use `+` and `-` to add or remove elements from collections.

#### Plus (+)
* Adds elements to a collection and returns a new collection.
```kt
val numbers = listOf(1, 2, 3)

val result = numbers + 4

println(result)

// [1, 2, 3, 4]
```
* You can also add another collection:
```kt
val first = listOf(1, 2)
val second = listOf(3, 4)

println(first + second)

// [1, 2, 3, 4]
```

#### Minus (-)
* Removes matching elements and returns a new collection.
```kt
val numbers = listOf(1, 2, 3, 4)

val result = numbers - 3

println(result)

// [1, 2, 4]
```
* You can also remove multiple elements:
```kt
val numbers = listOf(1, 2, 3, 4, 5)

println(numbers - listOf(2, 4))

// [1, 3, 5]
```
* **Remember:** These operators normally **create a new collection instead of modifying the original one**.

<br>

### Grouping
* Grouping means **organizing collection elements based on a specific condition or property**.
* The commonly used function is `groupBy()`.
```kt
val names = listOf(
    "John", "Anna", "James", "Alex", "Alice"
)

val grouped = names.groupBy {
    it.first()
}

println(grouped)
```
* Output:
```
{
    J=[John, James],
    A=[Anna, Alex, Alice]
}
```
* Explanation:
    - `groupBy()` groups elements based on the result of the lambda expression.
    - `it.first()` gets the first character of each name.
    - Names starting with the same letter are placed in the same group.
* Another Example:
```kt
val numbers = listOf(1, 2, 3, 4, 5, 6)

val grouped = numbers.groupBy {
    if (it % 2 == 0) "Even" else "Odd"
}

println(grouped)
```
* Output:
```
{
    Odd=[1, 3, 5],
    Even=[2, 4, 6]
}
```

<br>

### Retrieve Parts of Collections
* Kotlin provides functions that **allow you to retrieve specific portions of a collection**.
* Some common functions include:

![alt text](images/android-kotlin-dev-masterclass/2026-12-23_15-32.png)

* Examples:
```kt
val numbers = listOf(10, 20, 30, 40, 50)

println(numbers.take(3))
// [10, 20, 30]

println(numbers.takeLast(2))
// [40, 50]

println(numbers.drop(2))
// [30, 40, 50]

println(numbers.slice(1..3))
// [20, 30, 40]
```
* **Remember:** These functions help you get only the portion of a collection that you need.

<br>

### Retrieve Single Elements
* Sometimes **you only need one element** instead of an entire collection.
* Kotlin provides several functions for retrieving individual elements.

![alt text](images/android-kotlin-dev-masterclass/2026-12-23_15-33.png)

* Examples:
```kt
val numbers = listOf(10, 20, 30, 40, 50)

println(numbers.first())
// 10

println(numbers.last())
// 50

println(numbers.find { it > 25 })
// 30

println(numbers.elementAt(2))
// 30
```
* Example using `firstOrNull()`:
```kt
val numbers = emptyList<Int>()

println(numbers.firstOrNull())
// null
```
* **Remember:** Use `OrNull()` functions when a collection **might be empty or no matching element might exist**. They help avoid exceptions.

<br>

### Aggregate Operations
* Aggregate operations **calculate a single result from multiple collection elements**.
* These operations are **commonly used for mathematical calculations** and summaries.

![alt text](images/android-kotlin-dev-masterclass/2026-12-23_15-40.png)

* Examples:
```kt
val numbers = listOf(10, 20, 30, 40, 50)

println(numbers.sum())
// 150

println(numbers.average())
// 30.0

println(numbers.count())
// 5

println(numbers.minOrNull())
// 10

println(numbers.maxOrNull())
// 50
```
#### Understanding reduce() and fold()
* Both functions combine collection elements into one result.
#### `reduce()`:
```kt
val numbers = listOf(1, 2, 3, 4)

val result = numbers.reduce { total, number ->
    total + number
}

println(result)
// 10
```
#### `fold()`:
```kt
val numbers = listOf(1, 2, 3, 4)

val result = numbers.fold(10) { total, number ->
    total + number
}

println(result)
// 20
```
* The difference:
    - `reduce()` uses the first element as its initial value.
    - `fold()` allows you to provide your own initial value.
    - `fold()` also works with an empty collection, returning the initial value.
* **Remember:** Aggregate operations are **useful for calculating totals, averages, counts, and other summaries**.

<br>

### Comparable and Comparator
Both `Comparable` and `Comparator` are used to define how objects should be compared and sorted.

#### A. Comparable
* Comparable **defines the natural ordering of objects inside a class**.
* You implement the `compareTo()` function.
* Example:
```kt
data class Student(
    val name: String,
    val age: Int
) : Comparable<Student> {

    override fun compareTo(other: Student): Int {
        return this.age.compareTo(other.age)
    }
}
```
* Now let's sort students:
```kt
val students = listOf(
    Student("John", 22),
    Student("Anna", 19),
    Student("Mark", 21)
)

val sorted = students.sorted()

println(sorted)
```
* Output:
```
[
  Student(name=Anna, age=19),
  Student(name=Mark, age=21),
  Student(name=John, age=22)
]
```
* Explanation:
    - `Comparable` is implemented inside the class.
    - `compareTo()` defines the default sorting behavior.
    - Here, students are sorted by age in ascending order.

#### B. Comparator
* Comparator **defines an external or custom ordering without modifying the original class**.
* Example:
```kt
data class Student(
    val name: String,
    val age: Int
)

val students = listOf(
    Student("John", 22),
    Student("Anna", 19),
    Student("Mark", 21)
)

val sorted = students.sortedWith(
    compareBy { it.name }
)

println(sorted)
```
* Output:
```
[
  Student(name=Anna, age=19),
  Student(name=John, age=22),
  Student(name=Mark, age=21)
]
```
* Here, students are sorted alphabetically by name.

![alt text](images/android-kotlin-dev-masterclass/2026-12-23_15-47.png)

* For example, you can sort students by age or name using different comparators:

```kt
// Sort by age
students.sortedWith(compareBy { it.age })

// Sort by name
students.sortedWith(compareBy { it.name })

// Sort by age, descending
students.sortedByDescending { it.age }
```
* **Remember:** Use `Comparable` when a class has a **natural/default sorting order**. Use `Comparator` when you need **different sorting options**.

---

## Generics
* Generics allow you to **write reusable code that works with different data types while maintaining type safety**.
* Instead of creating separate functions or classes for String, Int, or other types, you can use a generic type.
* Example:
```kt
class Box<T>(val value: T)

fun main() {
    val stringBox = Box("Hello")
    val intBox = Box(100)

    println(stringBox.value) // Hello
    println(intBox.value)    // 100
}
```
* Here, `T` is a type parameter. It can represent different data types depending on how the class is used.

<br>

### Type Parameters & Casting

#### Type Parameters
* A type parameter is a **placeholder for a data type**. In Kotlin, it is commonly represented by letters such as `T`, `E`, `K`, or `V`.
* Example:
```kt
fun <T> display(value: T) {
    println(value)
}

fun main() {
    display("Hello")
    display(123)
    display(true)
}
```
* Output:
```
Hello
123
true
```
* Explanation:
    - `<T>` declares a generic type parameter.
    - `value: T` means the parameter can accept any type.
    - Kotlin automatically determines the type based on the argument.

#### Casting
* Casting means **converting or treating a value as another type**.
* Kotlin provides:
    - `as` – Unsafe casting. Throws an exception if the cast fails.
    - `as?` – Safe casting. Returns null if the cast fails.
* Example:
```kt
fun main() {
    val value: Any = "Hello Kotlin"

    val text = value as String
    println(text.length) // 12

    val number = value as? Int
    println(number) // null
}
```
* Explanation:
    - `Any` can hold different types of values. We use casting when we need to treat that value as a more specific type.

<br>

### Upper Bounds
* Upper bounds **restrict the types** that can be used as generic arguments.
* In simple terms, **they specify the allowed types** for a generic parameter.
* Kotlin uses `:` to define an upper bound.
* Example:
```kt
fun <T : Number> calculate(value: T) {
    println(value.toDouble())
}

fun main() {
    calculate(100)
    calculate(10.5)
}
```
* Output:
```
100.0
10.5
```
* Explanation:
    - `<T : Number>` means `T` must be a subtype of `Number`.
    - `Int`, `Double`, and `Float` are allowed.
    - `String` is **not allowed** because it is not a subtype of `Number`.

* For example, this will produce a compilation error:
```kt
calculate("Hello")
```
* Remember: Upper bounds are **used when you want to limit generic types** to specific classes or interfaces.

<br>

### Covariance & Contravariance
* These concepts describe how generic types behave when working with parent and child classes.
* Let's use this inheritance example:
```kt
open class Animal

class Dog : Animal()
```
* Here, `Dog` is a subclass of `Animal`.

#### Covariance (`out`)
* Covariance means **a generic type can accept a subtype** where its parent type is expected.
* Think of it as: `Producer = OUT`
* Example:
```kt
class Box<out T>(val value: T)

fun main() {
    val dogBox: Box<Dog> = Box(Dog())

    val animalBox: Box<Animal> = dogBox
}
```
* Explanation:
    - `out T` allows `T` to be returned or produced.
    - Since `Dog` is an `Animal`, `Box<Dog>` can be assigned to `Box<Animal>`.
    - This is useful when a class only provides or produces values.

#### Contravariance (`in`)
* Contravariance means **a generic type can accept a parent type** where a subtype is expected.
* Think of it as: `Consumer = IN`
* Example:
```kt
class Printer<in T> {
    fun print(value: T) {
        println(value)
    }
}

fun main() {
    val animalPrinter: Printer<Animal> = Printer()

    val dogPrinter: Printer<Dog> = animalPrinter

    dogPrinter.print(Dog())
}
```
* Explanation:
    - `in T` means the generic type consumes or accepts values.
    - A printer that accepts any `Animal` can also accept a `Dog`.
    - This allows `Printer<Animal>` to be assigned to `Printer<Dog>`.
* **Quick Comparison:**

![alt text](images/android-kotlin-dev-masterclass/2026-12-24_17-52.png)

* Easy way to remember:
    - `out` = You can get values out.
    - `in` = You can put values in.

<br>

### Type Erasure & Reified

#### Type Erasure
* Type erasure means **generic type information is generally unavailable** at runtime on the JVM.
* In simple terms, Kotlin knows the generic type during compilation, but that **information is erased** when the code runs on the JVM.
* Example:
```kt
fun <T> checkType(value: T) {
    // This is NOT allowed:
    // if (value is T) { }
}
```
* Why? Because Kotlin cannot directly check whether a value is of type T at runtime.
* For example, you cannot normally do:
```kt
if (value is T)
```
* This is because `T` has been erased at runtime.

#### Reified
* Reified **allows you to access a generic type at runtime**.
* To use it, you need:
    - An `inline` function.
    - The `reified` keyword.
* Example:
```kt
inline fun <reified T> checkType(value: Any) {
    if (value is T) {
        println("Correct type!")
    } else {
        println("Wrong type!")
    }
}

fun main() {
    checkType<String>("Hello")
    checkType<Int>("Hello")
}
```
* Output:
```
Correct type!
Wrong type!
```
* Explanation:
    - `inline` allows the function's code to be inserted at the call site.
    - `reified T` makes the actual type available for runtime checks.
    - We can now use `is T` to check the type.

<br>

### Where & 2 Upper Bounds

#### Where Clause
* A `where` clause allows you to specify additional restrictions on a generic type parameter.
* It is especially useful when **a generic type needs to implement multiple interfaces or inherit from a class and implement an interface**.
* Example:
```kt
interface Printable {
    fun print()
}

open class Person

class Student : Person(), Printable {
    override fun print() {
        println("I am a student")
    }
}

fun <T> display(value: T)
    where T : Person, T : Printable {

    value.print()
}

fun main() {
    display(Student())
}
```
* Output:
```
I am a student
```
* Explanation:
```kt
where T : Person, T : Printable
```
* This means:
    - `T` must be a subclass of `Person`.
    - `T` must also implement `Printable`.
* Both conditions must be satisfied.

#### Two Upper Bounds
* Kotlin allows a generic type parameter to have **multiple upper bounds**.
* For example:
```kt
fun <T> process(value: T)
    where T : Number, T : Comparable<T> {

    println(value.toDouble())
    println(value.compareTo(value))
}
```
* Explanation:
    - Here, `T` has two upper bounds:
        - `Number` – The type must be a numeric type.
        - `Comparable<T>` – The type must be comparable with its own type.
* This allows us to use methods from both `Number` and `Comparable`.
* **Important:** Kotlin allows only one class as an upper bound, but you can specify multiple interface bounds.

### Quick Review / Cheat Sheet

![alt text](images/android-kotlin-dev-masterclass/2026-12-24_18-04.png)

---

## Language Features

### Access Modifiers
* Access modifiers in Kotlin **determine where classes, functions, properties, and other elements can be accessed in a program**. They help **control the visibility and accessibility of code**.
* Kotlin has four access modifiers:
    - `public`: Accessible from anywhere. This is the default modifier.
    - `private`: Accessible **only within that kotlin file or class** (cannot be exported and imported to another file)
    - `protected`: Accessible **only inside/within the class and its subclasses**.
    - `internal`: Accessible within the same **module**.

* Examples:
```kt
class Student {
    public val name = "John"
    private val age = 20
    protected val grade = "A"
    internal val school = "ABC School"

    fun displayInfo() {
        println(name)
        println(age)
    }
}

fun main() {
    val student = Student()

    println(student.name)   // Allowed
    // println(student.age) // Error: private
}
```

* Explanation:
    - `name` can be accessed from anywhere.
    - `age` can only be accessed inside the Student class.
    - `grade` can be accessed inside Student and its subclasses.
    - `school` can be accessed within the same module.
* In short: Access modifiers control who can access different parts of your code.

<br>

### Packages & Imports
* Packages and imports help organize Kotlin code and make it **easier to reuse classes, functions, and other elements across different files**.
    - **Package:** A package groups related Kotlin classes and functions together.
    - **Import:** An import allows you to use classes or functions from another package without writing their complete package name.

* Example: Suppose you have a Kotlin file named `Student.kt`:
```kt
package school

class Student {
    fun introduce() {
        println("Hello! I am a student.")
    }
}
```
* Now, in another file named `Main.kt`:
```kt
package app

import school.Student

fun main() {
    val student = Student()
    student.introduce()
}
```
* Output:
```
Hello! I am a student.
```
* Note: You can import multiple functions from a package by using asterisk `*`. Example: `import school.*`
* Explanation:
    - `package school` places the `Student` class inside the `school` package.
    - `package app` places the main program inside the `app` package.
    - `import school.Student` allows the program to use the `Student` class.
    - `Student()` creates an object of the imported class.

* In short: Packages organize your code, while imports allow you to use code from other packages.

<br>

### Exceptions (Try/Catch/Finally)
* Exceptions are errors or unexpected events that occur while a program is running. Kotlin uses `try`, `catch`, and `finally` to handle exceptions and prevent unexpected program termination.
* There are three important parts:
    - **try:** Contains the code that might cause an exception.
    - **catch:** Handles the exception if an error occurs.
    - **finally:** Contains code that executes whether an exception occurs or not.

* Example:
```kt
fun main() {
    try {
        val number = 10 / 0
        println(number)
    } catch (e: ArithmeticException) {
        println("Error: Cannot divide by zero!")
    } finally {
        println("Program finished.")
    }
}
```
* Output:
```
Error: Cannot divide by zero!
Program finished.
```
* Explanation:
    - `try` attempts to divide 10 by 0.
    - Since division by zero is not allowed for integers, an `ArithmeticException` occurs.
    - `catch` handles the error and displays an error message instead of allowing the exception to go unhandled.
    - `finally` executes regardless of whether an exception occurs.

* In short: Try/catch/finally helps handle errors gracefully and allows your program to continue or clean up properly.

---

## Functional Programming
* Functional Programming (FP) is a programming style where **functions are treated as values**. This means you can:
    - Store functions in variables.
    - Pass functions as arguments to other functions.
    - Return functions from other functions.
    - Write cleaner and more reusable code.

### Lambda & Higher-Order Functions

#### Lambda Expressions
* A lambda is a **function without a name**. It allows you to write small pieces of functionality directly where you need them.
* Syntax:
```kt
{ parameters -> code }
```
* Example: 
```kt
fun main() {
    val greet = { name: String ->
        "Hello, $name!"
    }

    println(greet("John"))
}
```
* Output:
```
Hello, John!
```
* Explanation:
    - `greet` stores a lambda expression.
    - `name: String` is the parameter.
    - `->` separates the parameter from the function body.
    - `"Hello, $name!"` is the returned result.

#### Higher-Order Functions
* A higher-order function is a function that either:
    - Accepts another function as a parameter.
    - Returns a function as its result.
* Example:
```kt
fun calculate(
    a: Int,
    b: Int,
    operation: (Int, Int) -> Int
): Int {
    return operation(a, b)
}

fun main() {
    val result = calculate(10, 5) { x, y ->
        x + y
    }

    println(result)
}
```
* Output:
```
15
```
* Explanation:
    - `calculate()` is a higher-order function.
    - `operation` accepts a function as a parameter.
    - `(Int, Int) -> Int` means the function accepts two integers and returns an integer.
    - `{ x, y -> x + y }` is the lambda passed into calculate().
* Another example:
```kt
val numbers = listOf(1, 2, 3, 4, 5)

val doubled = numbers.map { number ->
    number * 2
}

println(doubled)
```
* Output:
```
[2, 4, 6, 8, 10]
```
* Here, `map()` is a higher-order function because it accepts a lambda.

<br>

### `it` Keyword
* The `it` keyword is an implicit parameter name used in Kotlin lambdas when there is **only ONE parameter and you don't explicitly name it**.
* Instead of writing the parameter name yourself, Kotlin automatically provides it.
* Example **without** `it`:
```kt
val numbers = listOf(1, 2, 3, 4, 5)

val doubled = numbers.map { number ->
    number * 2
}

println(doubled)
```
* Example **using** `it`:
```kt
val numbers = listOf(1, 2, 3, 4, 5)

val doubled = numbers.map {
    it * 2
}

println(doubled)
```
* Output: Both examples produce exactly the same result!
```
[2, 4, 6, 8, 10]
```
* Explanation:
    - `map` processes each item in the list.
    - `it` represents the current item being processed.
    - `it * 2` multiplies the current item by two.
* Another example:
```kt
val names = listOf("John", "Mary", "Alex")

names.forEach {
    println("Hello, $it!")
}
```
* Output:
```
Hello, John!
Hello, Mary!
Hello, Alex!
```

<br>

### Scope Functions (`let`, `run`, `apply`, `also`, `with`)
* Scope functions are Kotlin functions that allow you to **execute code within the context of an object**.
* They help make your **code shorter, cleaner, and easier to read**.
* Kotlin has five commonly used scope functions:

![alt text](images/android-kotlin-dev-masterclass/2026-12-27_14-15.png)

![alt text](images/android-kotlin-dev-masterclass/2026-12-27_14-39.png)

#### `let`
* Purpose: Used to **access an object and perform operations on it**. Commonly **used for null safety**.
    - Uses `it` to access the object.
    - Returns the result of the **lambda**.
* Example:
```kt
fun main() {
    val name: String? = "John"

    name?.let {
        println("Hello, $it!")
    }
}
```
* Output:
```
Hello, John!
```
* Explanation:
    - `name` is nullable (`String?`).
    - `?.let` executes the block only if `name` is not null.
    - `it` represents the non-null value of `name`.

#### `run`
* Purpose: Used to **perform multiple operations** on an object and return a result.
    - Uses `this` to access the object. 
    - Returns the **lambda** result.
* Example:
```kt
fun main() {
    val name = "John"

    val result = name.run {
        println("Name: $this")
        length
    }

    println("Length: $result")
}
```
* Output:
```
Name: John
Length: 4
```
* Explanation:
    - `this` refers to the object (`name`).
    - `length` gets the length of the string.
    - `run` returns `4`.

#### `apply`
* Purpose: Used to **configure or initialize an object**.
    - Uses `this` to access the object.
    - Returns the **original object**.
* Example:
```kt
data class Person(
    var name: String = "",
    var age: Int = 0
)

fun main() {
    val person = Person().apply {
        name = "John"
        age = 25
    }

    println(person)
}
```
* Output:
```
Person(name=John, age=25)
```
* Explanation:
    - `apply` lets you configure the object's properties.
    - You can directly access `name` and `age` without writing `person.name`.
    - It returns the original `Person` object.

#### `also`
* Purpose: Used to **perform additional actions on an object without changing the object itself**. Commonly used for **logging or debugging**.
    - Uses `it` to access the object.
    - Returns the **original** object.
* Example:
```kt
fun main() {
    val name = "John"

    val result = name.also {
        println("Original name: $it")
    }

    println(result)
}
```
* Output:
```
Original name: John
John
```
* Explanation:
    - `also` performs an additional action (printing the name).
    - `it` refers to the original object.
    - It returns the original object.

#### `with`
* Purpose: Used to **perform multiple operations on an object without repeatedly referencing its name**.
    - Uses `this` to access the object.
    - Returns the **lambda** result.
    - Unlike the other four, `with` is called as `with(object)`, **NOT** `object.with`.
* Example:
```kt
fun main() {
    val person = Person("John", 25)

    val result = with(person) {
        println(name)
        println(age)

        "Person information displayed!"
    }

    println(result)
}
```
* Output:
```
John
25
Person information displayed!
```
* Explanation:
    - `with(person)` executes the block using `person` as its context.
    - You can access `name` and `age` directly.
    - It returns the last expression in the block.

---

## Concurrency & Coroutines

### Threads
* A thread is the smallest unit of execution within a program. It **allows your application to perform multiple tasks at the same time without waiting for one task to finish** before starting another.
* For example:
    - Thread 1 downloads an image.
    - Thread 2 plays music.
    - Thread 3 updates the user interface.
* Example:
```kt
fun main() {
    val thread = Thread {
        println("Running in another thread!")
    }

    thread.start()

    println("Main thread is running!")
}
```
* Explanation:
    - `Thread { }` creates a new thread.
    - `start()` starts executing the thread.
    - The **main thread can continue working while the new thread runs**.
    - The **output order is not guaranteed** because both threads run independently.

<br>

### Coroutines Introduction

![alt text](images/android-kotlin-dev-masterclass/2026-12-28_14-26.png)

* Coroutines are lightweight units of execution that **allow you to perform asynchronous (multi-tasking) tasks** without blocking a thread.
* They are commonly used for:
    - API requests.
    - Database operations.
    - File operations.
    - Background tasks.
* Unlike traditional threads, **coroutines are lightweight** and **many coroutines can share a small number of threads**.
* Example:
```kt
import kotlinx.coroutines.*

fun main() = runBlocking {
    launch {
        delay(1000)
        println("Hello from Coroutine!")
    }

    println("Hello from Main!")
}
```
* Possible output:
```
Hello from Main!
Hello from Coroutine!
```
* Explanation:
    - `runBlocking` creates a coroutine scope and blocks the current thread until its children finish.
    - `launch` starts a new coroutine.
    - `delay(1000)` suspends the coroutine for one second without blocking its thread.
* Remember: **Coroutines are not threads**. They can suspend and resume on different threads depending on the dispatcher.

<br>

### Implementing Coroutines
* To use Kotlin Coroutines, you generally need the `kotlinx.coroutines` library.
* For example, in Gradle:
```kt
dependencies {
    implementation(
        "org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2"
    )
}
```
* There are three basic things to understand:
1. **Coroutine scope** – Defines the lifecycle of coroutines.
2. **Coroutine builder** – Starts a coroutine.
3. **Suspending function** – A function that can pause execution without blocking a thread.

* Example:
```kt
import kotlinx.coroutines.*

suspend fun getUser(): String {
    delay(1000)
    return "John"
}

fun main() = runBlocking {
    val user = getUser()
    println(user)
}
```
* Explanation:
    - `suspend` marks a function that can suspend execution.
    - `delay()` pauses the coroutine without blocking its thread.
    - `getUser()` returns a result after one second.
    - `runBlocking` provides a coroutine scope to call the suspending function.
* Remember: A `suspend` function **does not automatically run in the background**. It can suspend, but its execution context depends on how it is called.

<br>

### Coroutine Builders: `launch`, `async`, `runBlocking`
* Coroutine builders are functions used **to start coroutines**.
* There are three commonly used builders:

#### `launch`
* Starts a coroutine and returns a `Job`.
* Use it when you want to **execute something without returning a result**.
```kt
fun main() = runBlocking {
    val job = launch {
        delay(1000)
        println("Task completed!")
    }

    println("Waiting...")
    job.join()
}
```
* Explanation:
    - `launch` starts a coroutine.
    - `Job` represents the coroutine's lifecycle.
    - `join()` waits until the coroutine finishes.

#### `async`
* Starts a coroutine and returns a `Deferred` object, which represents a future result.
* **Use it when you need a value returned** from a coroutine.
```kt
fun main() = runBlocking {
    val result = async {
        delay(1000)
        100
    }

    println(result.await())
}
```
* Explanation:
    - `async` starts a coroutine.
    - `Deferred` represents the result that will eventually be available.
    - `await()` waits for the result and returns it.

#### `runBlocking`
* Creates a coroutine scope and blocks the current thread **until all its child coroutines finish**.
* It is commonly **used in simple examples and testing**.
```kt
fun main() = runBlocking {
    launch {
        delay(1000)
        println("Coroutine finished!")
    }

    println("Main is waiting...")
}
```
* Explanation:
    - `runBlocking` blocks the current thread.
    - It waits for its child coroutines to complete before returning.

![alt text](images/android-kotlin-dev-masterclass/2026-12-28_13-33.png)

<br>

### Cancellations, Timeouts, Exceptions
* These concepts help you manage coroutine execution safely.

#### Cancellation
* Cancellation means **stopping a coroutine before it finishes**.
* Example:
```kt
fun main() = runBlocking {
    val job = launch {
        repeat(10) {
            println("Working...")
            delay(500)
        }
    }

    delay(1200)
    job.cancelAndJoin()

    println("Coroutine cancelled!")
}
```
* Explanation:
    - `cancel()` requests cancellation.
    - `join()` waits for completion.
    - `cancelAndJoin()` cancels the coroutine and waits until it finishes.

#### Timeouts
* A timeout **automatically cancels an operation if it takes too long**.
* Example:
```kt
fun main() = runBlocking {
    try {
        withTimeout(2000) {
            repeat(10) {
                println("Working...")
                delay(500)
            }
        }
    } catch (e: TimeoutCancellationException) {
        println("Task timed out!")
    }
}
```
* Explanation:
    - `withTimeout(2000)` gives the coroutine two seconds.
    - If the operation takes longer, it gets cancelled.
    - `TimeoutCancellationException` can be caught to handle the timeout.

#### Exceptions
* Exceptions are **errors that occur while a coroutine is executing**.
* Example:
```kt
fun main() = runBlocking {
    try {
        val result = async {
            throw Exception("Something went wrong!")
        }

        result.await()

    } catch (e: Exception) {
        println("Error: ${e.message}")
    }
}
```
* Explanation:
    - The coroutine throws an exception.
    - `await()` retrieves the result and propagates the exception.
    - `try-catch` handles the error.

<br>

### Structured Concurrency
* Structured concurrency means that **coroutines should be organized within a parent-child relationship** and **have a clearly defined lifecycle**.
* A parent coroutine manages its child coroutines.
* For example:
    - A parent starts two child coroutines.
    - The parent waits for both children to finish.
    - If the parent is cancelled, its children are cancelled too.
* Example:
```kt
fun main() = runBlocking {
    launch {
        launch {
            delay(1000)
            println("Child 1 finished")
        }

        launch {
            delay(1500)
            println("Child 2 finished")
        }

        println("Parent started")
    }

    println("Main finished")
}
```
* Explanation:
    - The outer `launch` is the parent coroutine.
    - The two inner `launch` blocks are child coroutines.
    - The parent waits for its children before completing.
    - `runBlocking` also waits for its child coroutine hierarchy.

<br>

### Sequential, Parallel, and Lazy Execution
* These describe different ways of executing coroutines.

#### Sequential Execution
* **Tasks execute one after another**. The next task starts after the previous task finishes.
* Example:
```kt
fun main() = runBlocking {
    val result1 = async {
        delay(1000)
        10
    }.await()

    val result2 = async {
        delay(1000)
        20
    }.await()

    println(result1 + result2)
}
```
* Explanation:
    - The first task starts and finishes before the second task starts.
    - Total execution time is approximately two seconds.

#### Parallel (Concurrent) Execution
* Tasks are started without waiting for one another, allowing their work to **overlap**.
* Example:
```kt
fun main() = runBlocking {
    val task1 = async {
        delay(1000)
        10
    }

    val task2 = async {
        delay(1000)
        20
    }

    println(task1.await() + task2.await())
}
```
* Explanation:
    - Both coroutines start immediately.
    - They perform their work concurrently.
    - `await()` retrieves their results.
    - Total execution time is approximately one second.

#### Lazy Execution
* Lazy execution means **a coroutine does not start immediately**. It **starts only when explicitly requested**.
* Example:
```kt
fun main() = runBlocking {
    val task = async(start = CoroutineStart.LAZY) {
        delay(1000)
        100
    }

    println("Coroutine not started yet")

    println(task.await())
}
```
* Explanation:
    - `CoroutineStart.LAZY` delays coroutine execution.
    - The coroutine starts when `await()` is called.
    - You can also start it explicitly using `start()`.

<br>

### `withContext`
* `withContext` is **used to switch the coroutine's execution context** or dispatcher.
* It is **commonly used to move heavy operations away from the main thread**.
* Common dispatchers:
    - `Dispatchers.Main` – UI operations (Android).
    - `Dispatchers.IO` – Network and database operations.
    - `Dispatchers.Default` – CPU-intensive operations.
    - `Dispatchers.Unconfined` – Starts in the current thread and has special resumption behavior; rarely needed in normal application code.
* Example:
```kt
import kotlinx.coroutines.*

fun main() = runBlocking {
    val result = withContext(Dispatchers.IO) {
        delay(1000)
        "Data downloaded!"
    }

    println(result)
}
```
* Explanation:
    - `withContext(Dispatchers.IO)` switches to the IO dispatcher.
    - The operation runs in an IO-appropriate coroutine context.
    - `withContext` suspends the caller until the block finishes.
    - The result is returned to the caller.

<br>

### Summary

![alt text](images/android-kotlin-dev-masterclass/2026-12-28_14-02.png)

#### How Everything Connects

![alt text](images/android-kotlin-dev-masterclass/2026-12-28_14-03.png)

---