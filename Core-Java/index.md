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

| Operator       | Meaning     | Example                     |
| -------------- | ----------- | --------------------------- |
| `&&`           | Logical AND | `x > 10 && x < 20`          |
| `&#124;&#124;` | Logical OR  | `x < 5 &#124;&#124; x > 15` |
| `!`            | Logical NOT | `!(x > 10)`                 |

```java
int age = 25;
System.out.println(age > 18 && age < 60);  // true
```

---

## Control Flow, Loops & Classes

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
