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