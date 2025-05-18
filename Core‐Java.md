# Java-Spring Wiki: Basic Java Concepts

---

## 📘 01 - First Code In Java

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

- `main` method: Entry point of any Java program
- `System.out.println`: Prints output to console
- Java class name should match file name (HelloWorld.java)

---

## ⚙️ 02 - How Java Works

- Java code (`.java`) is compiled by `javac` → creates Bytecode (`.class`)
- Bytecode runs on **JVM (Java Virtual Machine)**
- **JRE (Java Runtime Environment)**: Contains JVM + libraries to run Java apps
- **JDK (Java Development Kit)**: Contains JRE + development tools like `javac`, `javadoc`

---

## 🔤 03 - Variables in Java

```java
int age = 25;
String name = "John";
```

- A variable is a named memory location to store data
- Every variable has a **type**, a **name**, and optionally a **value**
- Java is **strongly typed** — must declare type

---

## 📚 04 - Data Types in Java

### ➤ Primitive Data Types:

- `int`, `byte`, `short`, `long`, `float`, `double`, `char`, `boolean`

### ➤ Non-Primitive (Reference) Types:

- `String`, `Arrays`, `Objects`, Classes, Interfaces

```java
int x = 10;
boolean isJavaFun = true;
```

---

## 🔢 05 - Literal

- Fixed values assigned directly to variables

```java
int age = 30;        // 30 is an integer literal
char grade = 'A';    // 'A' is a char literal
String name = "Alice";  // "Alice" is a String literal
```

---

## 🔁 06 - Type Conversion

### ➤ Widening (Automatic)

Converting smaller to larger type — Safe

```java
int x = 10;
double y = x;
```

### ➤ Narrowing (Manual)

Converting larger to smaller type — Risky, needs cast

```java
double a = 12.34;
int b = (int) a;
```

---

## ➕ 07 - Assignment Operators

Used to assign values to variables:

| Operator | Example  | Meaning       |
| -------- | -------- | ------------- |
| `=`      | `x = 5`  | Assign 5 to x |
| `+=`     | `x += 2` | x = x + 2     |
| `-=`     | `x -= 2` | x = x - 2     |
| `*=`     | `x *= 3` | x = x \* 3    |
| `/=`     | `x /= 2` | x = x / 2     |

```java
int a = 5;
a += 3;  // a = 8
```

---

## ⚖️ 08 - Relational Operators

Used to compare two values, return `true` or `false`:

| Operator | Description      | Example  |
| -------- | ---------------- | -------- |
| `==`     | Equal to         | `x == y` |
| `!=`     | Not equal to     | `x != y` |
| `>`      | Greater than     | `x > y`  |
| `<`      | Less than        | `x < y`  |
| `>=`     | Greater or equal | `x >= y` |
| `<=`     | Less or equal    | `x <= y` |

```java
int a = 10, b = 20;
System.out.println(a < b);  // true
```

---

## 🧠 09 - Logical Operators

Used to combine multiple conditions:

| Operator | Meaning     | Example             |
| -------- | ----------- | ------------------- |
| `&&`     | Logical AND | `x > 10 && x < 20`  |
| `\|\|`   | Logical OR  | `x < 5 \|\| x > 15` |
| `!`      | Logical NOT | `!(x > 10)`         |

```java
int age = 25;
System.out.println(age > 18 && age < 60);  // true
```

---

## 🔀 10 - If Else Statement

```java
int age = 20;
if (age >= 18) {
    System.out.println("You are an adult.");
} else {
    System.out.println("You are not an adult.");
}
```

- Checks condition and executes one of two blocks

---

## 🔁 11 - If Else If Ladder

```java
int marks = 85;

if (marks >= 90) {
    System.out.println("Grade A");
} else if (marks >= 75) {
    System.out.println("Grade B");
} else if (marks >= 60) {
    System.out.println("Grade C");
} else {
    System.out.println("Fail");
}
```

- Used for multiple conditions

---

## ❔ 12 - Ternary Operator

```java
int age = 18;
String status = (age >= 18) ? "Adult" : "Minor";
System.out.println(status);
```

- Short form of if-else
- Syntax: `condition ? value_if_true : value_if_false`

---

## 🔄 13 - Switch Statement

```java
int day = 2;

switch (day) {
    case 1: System.out.println("Monday"); break;
    case 2: System.out.println("Tuesday"); break;
    case 3: System.out.println("Wednesday"); break;
    default: System.out.println("Invalid day");
}
```

- Matches a value against multiple cases

---

## 🔁 14 - Need For Loops

- Used to repeat actions multiple times
- Helps reduce redundancy

```java
System.out.println("Hello");
System.out.println("Hello");
System.out.println("Hello");
// Use loop instead of writing it again and again
```

---

## 🔁 15 - While Loop

```java
int i = 1;
while (i <= 5) {
    System.out.println(i);
    i++;
}
```

- Entry-controlled loop
- Runs while condition is true

---

## 🔁 16 - Do While Loop

```java
int i = 1;
do {
    System.out.println(i);
    i++;
} while (i <= 5);
```

- Exit-controlled loop
- Runs **at least once**, even if condition is false

---

## 🔁 17 - For Loop

```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

- Compact loop with init, condition, increment in one line
- Best for known number of iterations

---

## ❓ 18 - Which Loop To Use?

| Loop Type  | Use When                      |
| ---------- | ----------------------------- |
| `for`      | Fixed iterations              |
| `while`    | Unknown, condition-based loop |
| `do-while` | At least one execution needed |

---

## 🧱 19 - Class and Object Theory

- **Class**: Blueprint for objects (defines properties and behavior)

```java
class Car {
    String brand;
    void start() {
        System.out.println("Car started");
    }
}
```

- **Object**: Instance of a class

```java
Car c = new Car();
```

---

## ⚙️ 20 - Class and Object Practical

```java
class Student {
    String name;
    int age;

    void study() {
        System.out.println(name + " is studying.");
    }
}

public class TestStudent {
    public static void main(String[] args) {
        Student s1 = new Student();
        s1.name = "Rahul";
        s1.age = 21;
        s1.study();  // Output: Rahul is studying.
    }
}
```

- Object accesses members using dot (`.`) operator
- Each object has its own copy of instance variables

---

---

## ⚙️ 21 - JDK, JRE, JVM

- **JDK (Java Development Kit)**: Complete package for Java dev — includes JRE + compilers (`javac`) + debugging tools.
- **JRE (Java Runtime Environment)**: Provides environment to run Java programs — includes JVM + libraries.
- **JVM (Java Virtual Machine)**: Executes `.class` bytecode on any platform.

```java
// Compilation
javac Hello.java

// Execution
java Hello
```

---

## 🔧 22 - Methods

- A method is a block of code that performs a task.
- Improves reusability and structure of code.

```java
public static void greet() {
    System.out.println("Hello!");
}

public static void main(String[] args) {
    greet(); // Method call
}
```

- `public static`: Modifier
- `void`: Return type
- `greet()`: Method name

---

## 🔁 23 - Method Overloading

- Defining multiple methods with **same name but different parameters**.
- Compile-time polymorphism.

```java
public void show(int a) {
    System.out.println("Integer: " + a);
}

public void show(String s) {
    System.out.println("String: " + s);
}
```

---

## 🧠 24 - Stack and Heap

| Memory Area | Stores                        | Characteristics                     |
| ----------- | ----------------------------- | ----------------------------------- |
| Stack       | Local variables, method calls | Fast, last-in-first-out (LIFO)      |
| Heap        | Objects, instance variables   | Slower, used for dynamic allocation |

```java
int x = 5; // Stored in stack
Car car = new Car(); // 'car' ref in stack, object in heap
```

---

## 🧮 25 - Need of an Array

- Stores **multiple values** of same type under one variable.
- Avoids creating many individual variables.

```java
int[] marks = {80, 90, 85};
System.out.println(marks[1]); // 90
```

---

## 🔢 26 - Creation of Array

### ➤ Declaration and Initialization

```java
int[] nums = new int[3];  // [0, 0, 0]
nums[0] = 10;
```

### ➤ Direct Initialization

```java
int[] nums = {10, 20, 30};
```

---

## 🔳 27 - Multi Dimensional Array

- Useful for matrices and tabular data.

```java
int[][] matrix = {
    {1, 2},
    {3, 4}
};

System.out.println(matrix[0][1]); // 2
```

- Rows and columns: `matrix[row][column]`

---

## 🧩 28 - Jagged and 3D Array

### ➤ Jagged Array

- Arrays of arrays with different lengths.

```java
int[][] jagged = new int[2][];
jagged[0] = new int[]{1, 2};
jagged[1] = new int[]{3, 4, 5};
```

### ➤ 3D Array

```java
int[][][] threeD = new int[2][2][2];
threeD[0][0][0] = 1;
```

---

## ⚠️ 29 - Drawbacks of Array

- Fixed size (cannot grow/shrink dynamically).
- Only stores same data type.
- No built-in methods like search, sort.

➡️ Use **ArrayList** or **Collections** for more flexibility.

---

## 🧱 30 - Array of Objects

- An array that holds multiple objects.

```java
class Student {
    String name;
    Student(String name) {
        this.name = name;
    }
}

Student[] students = new Student[2];
students[0] = new Student("Alice");
students[1] = new Student("Bob");

System.out.println(students[0].name);
```

---

## 🔁 31 - Enhanced For Loop

- Used to iterate over arrays/collections **without index**.

```java
int[] nums = {10, 20, 30};

for (int n : nums) {
    System.out.println(n);
}
```

- Read-only loop: can't modify array elements directly.

---

## 🔤 32 - What is String

- `String` is a class in Java used to store sequences of characters.
- Strings are **immutable**, meaning once created, they can't be changed.

```java
String name = "Java";
System.out.println(name);
```

---

## 🔁 33 - Mutable vs Immutable String

- **Immutable:** `String` — can't be changed once created.
- **Mutable:** `StringBuilder`, `StringBuffer` — can be modified.

```java
String s = "Hello";
s.concat(" World"); // No change to s

StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");  // Changes sb
```

---

## 🧱 34 - StringBuffer and StringBuilder

- Both are **mutable** classes for handling strings.

| Feature     | StringBuffer | StringBuilder |
| ----------- | ------------ | ------------- |
| Thread-safe | ✅ Yes       | ❌ No         |
| Performance | Slower       | Faster        |

```java
StringBuffer sb1 = new StringBuffer("Hello");
sb1.append(" Java");

StringBuilder sb2 = new StringBuilder("Hello");
sb2.append(" World");
```

---

## 🔗 35 - Static Variable

- Shared among **all instances** of a class.

```java
class Student {
    static String school = "ABC";
    String name;
}
```

- Change in one object affects all others.

---

## ⚙️ 36 - Static Block

- Executes **once** when class is loaded. Used for static initializations.

```java
class Demo {
    static {
        System.out.println("Static block runs first!");
    }
}
```

---

## ⚙️ 37 - Static Method

- Belongs to class, not objects.
- Can only access other **static** members directly.

```java
class Utils {
    static void printMessage() {
        System.out.println("Hello from static method");
    }
}
```

---

## 🔒 38 - Encapsulation

- Wrapping data and methods into a single unit (class).
- Use `private` fields + `public` getter/setter methods.

```java
class Person {
    private String name;

    public String getName() { return name; }
    public void setName(String n) { name = n; }
}
```

---

## 🧰 39 - Getters and Setters

- Used to read/write **private** variables safely.

```java
class Car {
    private int speed;

    public int getSpeed() {
        return speed;
    }

    public void setSpeed(int s) {
        speed = s;
    }
}
```

---

## 🔁 40 - This Keyword

- Refers to **current object**.

```java
class Book {
    String title;

    Book(String title) {
        this.title = title;  // 'this' resolves ambiguity
    }
}
```

---

## 🏗️ 41 - Constructor

- Special method to initialize objects.
- Name = Class name, No return type.

```java
class Dog {
    Dog() {
        System.out.println("Dog created");
    }
}
```

---

## 🆚 42 - Default vs Parameterized Constructor

- **Default Constructor:** No arguments.
- **Parameterized:** Takes arguments.

```java
class Car {
    Car() {
        System.out.println("Default");
    }

    Car(String name) {
        System.out.println("Car: " + name);
    }
}
```

---

## 🔁 43 - This and Super Method

- `this()` calls another constructor in same class.
- `super()` calls parent class constructor.

```java
class A {
    A() {
        System.out.println("Parent");
    }
}

class B extends A {
    B() {
        super(); // Call to A()
        System.out.println("Child");
    }
}
```

---

## ✍️ 44 - Naming Convention

- Classes: `PascalCase` → `EmployeeDetails`
- Variables & Methods: `camelCase` → `employeeName`
- Constants: `UPPER_CASE` → `MAX_SPEED`

```java
int maxSpeed = 100;
class EmployeeDetails {}
```

---

## 🔎 45 - Anonymous Object

- Object without a name (not stored in variable).

```java
new Student().display();  // Used once
```

- Useful when no reuse is needed.

---

## 🧬 46 - Need of Inheritance

- To **reuse code** and avoid duplication.
- Helps in **code organization** and maintainability.
- Promotes **code reusability** by inheriting properties from a parent class.

---

## 🧬 47 - What is Inheritance

- Inheritance allows a class to **acquire properties** and behaviors of another class.
- `extends` keyword is used.

```java
class Animal {
    void sound() {
        System.out.println("Animal makes sound");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Dog barks");
    }
}
```

---

## 🧬 48 - Single and Multilevel Inheritance

- **Single Inheritance:** One class inherits from another.
- **Multilevel Inheritance:** A class inherits from a derived class.

```java
// Single
class A {
    void display() {}
}
class B extends A {}

// Multilevel
class C extends B {}
```

---

## 🚫 49 - Multiple Inheritance

- Java **doesn't support** multiple inheritance with classes to avoid ambiguity.
- Can be achieved using **interfaces**.

```java
interface A { void show(); }
interface B { void show(); }
class C implements A, B {
    public void show() {
        System.out.println("Multiple Inheritance via Interface");
    }
}
```

---

## 🔁 50 - Method Overriding

- Redefining a method in subclass.
- Runtime polymorphism.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Cat extends Animal {
    void sound() {
        System.out.println("Meow");
    }
}
```

---

## 📦 51 - Packages

- Group of related classes and interfaces.
- Helps in organizing code and avoiding conflicts.

```java
package mypackage;
public class MyClass {
    public void show() {
        System.out.println("Inside package");
    }
}
```

---

## 🔐 52 - Access Modifiers

| Modifier    | Class | Package | Subclass | World |
| ----------- | ----- | ------- | -------- | ----- |
| `private`   | ✅    | ❌      | ❌       | ❌    |
| `default`   | ✅    | ✅      | ❌       | ❌    |
| `protected` | ✅    | ✅      | ✅       | ❌    |
| `public`    | ✅    | ✅      | ✅       | ✅    |

---

## 🔁 53 - Polymorphism

- **Compile-time (Method Overloading)** and **Runtime (Method Overriding)** polymorphism.
- One method behaves differently based on context.

---

## ⚡ 54 - Dynamic Method Dispatch

- Process where call to overridden method is resolved at runtime.
- Enables runtime polymorphism.

```java
Animal a = new Cat();
a.sound();  // Meow
```

---

## 🔒 55 - Final Keyword

- Used to **restrict** changes.

```java
final int MAX = 100;       // constant
final class A {}           // cannot be inherited
final void show() {}       // cannot be overridden
```

---

## 🔗 56 - Object Class Methods

- `equals()`, `toString()`, `hashCode()` — inherited from `Object` class.

```java
Object obj = new Object();
obj.toString();
obj.hashCode();
obj.equals(new Object());
```

---

## 🔁 57 - Upcasting and Downcasting

- **Upcasting:** Child → Parent (safe)
- **Downcasting:** Parent → Child (needs cast)

```java
Animal a = new Dog();       // Upcasting
Dog d = (Dog) a;            // Downcasting
```

---

## 🧰 58 - Abstract Keyword

- Abstract class can't be instantiated.
- Abstract method must be implemented in subclass.

```java
abstract class Shape {
    abstract void draw();
}

class Circle extends Shape {
    void draw() {
        System.out.println("Drawing Circle");
    }
}
```

---

## 🔐 59 - Inner Class

- Class defined inside another class.

```java
class Outer {
    class Inner {
        void msg() {
            System.out.println("Inner Class");
        }
    }
}
```

---

## ❓ 60 - Anonymous Inner Class

- Inner class **without name** defined for **instantiating interface or abstract class**.

```java
Runnable r = new Runnable() {
    public void run() {
        System.out.println("Anonymous Inner Class");
    }
};
```

---

## 🧱 61 - Abstract and Anonymous Inner Class

- Anonymous class can be used to **extend an abstract class** on-the-fly.

```java
abstract class Animal {
    abstract void sound();
}

Animal a = new Animal() {
    void sound() {
        System.out.println("Roar");
    }
};
```

---

## 🧩 62 - What is Interface

- Interface is a **blueprint of a class**.
- It can contain **abstract methods**, **constants**, and **default/static methods**.

```java
interface Animal {
    void makeSound(); // implicitly public and abstract
}
```

---

## 🧠 63 - More on Interfaces

- Interfaces can have **default** and **static** methods (Java 8+).

```java
interface Animal {
    void makeSound();

    default void eat() {
        System.out.println("Animal eats food.");
    }

    static void sleep() {
        System.out.println("Animal is sleeping.");
    }
}
```

---

## 🚀 64 - Need of Interface

- Supports **abstraction** and **multiple inheritance**.
- Promotes **loose coupling** and reusability.

```java
interface Flyable {
    void fly();
}

interface Swimmable {
    void swim();
}

class Duck implements Flyable, Swimmable {
    public void fly() {
        System.out.println("Duck flies.");
    }

    public void swim() {
        System.out.println("Duck swims.");
    }
}
```

---

## 🎯 65 - What is Enum

- Enum defines a **fixed set of constants**.
- Improves type safety and readability.

```java
enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}
```

---

## 🔁 66 - Enum If and Switch

- Enum values can be used with `if` and `switch`.

```java
Day today = Day.MONDAY;

if (today == Day.MONDAY) {
    System.out.println("Start of the week");
}

switch (today) {
    case MONDAY:
        System.out.println("Start of work week");
        break;
    case SUNDAY:
        System.out.println("Weekend!");
        break;
}
```

---

## 🧰 67 - Enum Class

- Enums can have **fields**, **constructors**, and **methods**.

```java
enum Color {
    RED("Red Color"),
    GREEN("Green Color"),
    BLUE("Blue Color");

    private String description;

    Color(String desc) {
        this.description = desc;
    }

    public String getDescription() {
        return description;
    }
}

// Usage
Color c = Color.RED;
System.out.println(c.getDescription()); // Output: Red Color
```

---

## 🏷️ 68 - What is Annotation

- Annotations provide **metadata** to Java code.
- Used by compiler and tools for checks or configuration.

```java
@Override
public String toString() {
    return "Custom toString";
}

@SuppressWarnings("unchecked")
public void test() {
    List list = new ArrayList(); // Warning suppressed
}
```

---

## ✅ 69 - Functional Interface

- An interface with **only one abstract method**.
- Ideal for **lambda expressions**.

```java
@FunctionalInterface
interface Calculator {
    int operate(int a, int b);
}
```

---

## ⚡ 70 - Lambda Expression

- **Short syntax** to implement functional interfaces.

```java
Calculator add = (a, b) -> a + b;
System.out.println(add.operate(5, 3)); // Output: 8
```

---

## 🔙 71 - Lambda Expression with Return

- Lambda expressions can include **return statements**.

```java
Calculator multiply = (a, b) -> {
    return a * b;
};
System.out.println(multiply.operate(4, 5)); // Output: 20
```

---

## 🧩 72 - Types of Interface

- **Normal Interface:** regular interface with methods.
- **Functional Interface:** only one abstract method.
- **Marker Interface:** no methods, used for metadata (e.g., `Serializable`).
- **Tagging Interface:** similar to marker, conveys special meaning.

```java
// Marker Interface
interface Serializable {}

// Functional Interface
@FunctionalInterface
interface Printer {
    void print(String msg);
}
```

---

## ⚠️ 73 - What is Exception

- An **exception** is an event that disrupts the normal flow of the program.
- Java provides a robust **exception handling** mechanism.

```java
int a = 10, b = 0;
int result = a / b; // This throws ArithmeticException
```

---

## 🧯 74 - Exception Handling Using Try Catch

- Use `try` block to write code that may throw an exception.
- Use `catch` block to handle the exception.

```java
try {
    int a = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero");
}
```

---

## 🔁 75 - Try with Multiple Catch

- Handle different exception types using multiple `catch` blocks.

```java
try {
    String s = null;
    System.out.println(s.length());
} catch (NullPointerException e) {
    System.out.println("Null pointer caught");
} catch (Exception e) {
    System.out.println("General exception caught");
}
```

---

## 🧬 76 - Exception Hierarchy

- All exceptions inherit from `Throwable`.
- Two main branches: **Error** and **Exception**.
  - `Exception` → checked/unchecked
  - `Error` → serious issues (e.g., `OutOfMemoryError`)

```java
// Throwable
//  ├── Exception (Checked / Unchecked)
//  └── Error
```

---

## 🧨 77 - Exception Throw Keyword

- `throw` is used to **explicitly throw** an exception.

```java
public void validateAge(int age) {
    if (age < 18) {
        throw new IllegalArgumentException("Age must be 18 or above");
    }
}
```

---

## 🛠️ 78 - Custom Exception

- Create your own exception by extending `Exception` or `RuntimeException`.

```java
class MyException extends Exception {
    public MyException(String message) {
        super(message);
    }
}

throw new MyException("This is a custom exception");
```

---

## 📦 79 - Ducking Exception using Throws

- `throws` keyword is used to **declare exceptions** a method might throw.

```java
public void readFile() throws IOException {
    FileReader fr = new FileReader("file.txt");
}
```

---

## 🧑‍💻 80 - User Input using BufferedReader and Scanner

- Two common ways to read input from the user.

```java
// Using Scanner
Scanner sc = new Scanner(System.in);
String name = sc.nextLine();

// Using BufferedReader
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
String input = br.readLine();
```

---

## 🧹 81 - Try with Resources

- Automatically closes resources (like files, streams) after use.

```java
try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
    String line = br.readLine();
    System.out.println(line);
} catch (IOException e) {
    e.printStackTrace();
}
```

---

## 🔄 82 - Threads

- A **thread** is a lightweight subprocess — smallest unit of execution.
- Java provides multithreading support via `Thread` class and `Runnable` interface.

```java
class MyThread extends Thread {
    public void run() {
        System.out.println("Thread is running");
    }
}

MyThread t = new MyThread();
t.start();
```

---

## 👥 83 - Multiple Threads

- Multiple threads can run **concurrently** using `start()` method.

```java
class MyThread extends Thread {
    public void run() {
        System.out.println("Running: " + Thread.currentThread().getName());
    }
}

MyThread t1 = new MyThread();
MyThread t2 = new MyThread();

t1.start();
t2.start();
```

---

## 💤 84 - Thread Priority and Sleep

- Threads have priority from `1 (MIN)` to `10 (MAX)`.
- `sleep()` pauses execution for a specified time.

```java
Thread t = new Thread(() -> {
    try {
        Thread.sleep(1000); // sleep for 1 second
        System.out.println("Woke up!");
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
});

t.setPriority(Thread.MAX_PRIORITY);
t.start();
```

---

## 🆚 85 - Runnable vs Thread

- `Thread` is a class; `Runnable` is an interface.
- Use `Runnable` for better **OOP design** (separation of logic and execution).

```java
// Using Runnable
class MyRunnable implements Runnable {
    public void run() {
        System.out.println("Runnable running");
    }
}

Runnable r = new MyRunnable();
Thread t = new Thread(r);
t.start();
```

---

## ⚔️ 86 - Race Condition

- Occurs when multiple threads **access shared data** simultaneously.
- Use `synchronized` keyword to prevent it.

```java
class Counter {
    int count = 0;

    synchronized void increment() {
        count++;
    }
}
```

---

## 🔄 87 - Thread States

- Thread lifecycle states:
  - **NEW**
  - **RUNNABLE**
  - **BLOCKED**
  - **WAITING / TIMED_WAITING**
  - **TERMINATED**

```java
Thread t = new Thread(() -> System.out.println("Running"));
System.out.println(t.getState()); // NEW

t.start();
System.out.println(t.getState()); // RUNNABLE or TERMINATED (depending on timing)
```

---

## 📚 88 - Collection API

- Part of `java.util` package.
- Provides **data structures** like `List`, `Set`, `Map`.
- Supports **algorithms**, **generics**, and **iteration**.

```java
List<String> list = new ArrayList<>();
Set<Integer> set = new HashSet<>();
Map<Integer, String> map = new HashMap<>();
```

---

## 🧾 89 - ArrayList

- **Resizable array** implementation of `List`.
- Allows **duplicate elements**, maintains **insertion order**.

```java
List<String> names = new ArrayList<>();
names.add("Alice");
names.add("Bob");
System.out.println(names.get(0)); // Alice
```

---

## 🧺 90 - Set

- A **collection with no duplicates**.
- Implementations: `HashSet`, `LinkedHashSet`, `TreeSet`.

```java
Set<String> fruits = new HashSet<>();
fruits.add("Apple");
fruits.add("Banana");
fruits.add("Apple"); // Ignored
System.out.println(fruits); // [Apple, Banana]
```

---

## 🗺️ 91 - Map

- A **key-value pair** data structure.
- Key must be **unique**; value can be duplicate.

```java
Map<Integer, String> users = new HashMap<>();
users.put(1, "Alice");
users.put(2, "Bob");
System.out.println(users.get(1)); // Alice
```

---

## ⚖️ 92 - Comparator vs Comparable

- **Comparable**: Natural ordering (implements `compareTo()`).
- **Comparator**: Custom sorting logic (implements `compare()`).

```java
// Comparable
class Student implements Comparable<Student> {
    int marks;
    public int compareTo(Student s) {
        return this.marks - s.marks;
    }
}

// Comparator
Comparator<Student> byName = (a, b) -> a.name.compareTo(b.name);
```

---

## 🚰 93 - Need of Stream API

- Simplifies operations on **collections** like **filtering, mapping, reducing**.
- Promotes **functional programming**.

```java
List<String> names = Arrays.asList("John", "Jane", "Jack");
names.stream().filter(n -> n.startsWith("J")).forEach(System.out::println);
```

---

## 🔁 94 - forEach Method

- `forEach()` is used to **iterate over collections** using a lambda.

```java
List<String> list = Arrays.asList("A", "B", "C");
list.forEach(item -> System.out.println(item));
```

---

## 🔤 95 - Stream API

- Stream is a **pipeline** of operations on a collection.
- Lazily evaluated, functional-style processing.

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
numbers.stream()
       .filter(n -> n % 2 == 0)
       .map(n -> n * n)
       .forEach(System.out::println);
```

---

## 🔂 96 - Map Filter Reduce Sorted

- Common **Stream operations**:
  - `map()` – transform
  - `filter()` – select
  - `reduce()` – aggregate
  - `sorted()` – sort

```java
int sum = Arrays.asList(1, 2, 3, 4, 5)
    .stream()
    .filter(n -> n % 2 == 0)
    .map(n -> n * 2)
    .reduce(0, Integer::sum); // 2*2 + 4*2 = 4 + 8 = 12

System.out.println(sum); // 12
```

---
