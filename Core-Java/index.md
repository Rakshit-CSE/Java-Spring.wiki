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

| Operator | Example | Meaning           |
|----------|---------|-------------------|
| `=`      | `x = 5` | Assign 5 to x     |
| `+=`     | `x += 2`| x = x + 2         |
| `-=`     | `x -= 2`| x = x - 2         |
| `*=`     | `x *= 3`| x = x * 3         |
| `/=`     | `x /= 2`| x = x / 2         |

```java
int a = 5;
a += 3;  // a = 8
```

---

## ⚖️ 08 - Relational Operators

Used to compare two values, return `true` or `false`:

| Operator | Description        | Example       |
|----------|--------------------|---------------|
| `==`     | Equal to           | `x == y`      |
| `!=`     | Not equal to       | `x != y`      |
| `>`      | Greater than       | `x > y`       |
| `<`      | Less than          | `x < y`       |
| `>=`     | Greater or equal   | `x >= y`      |
| `<=`     | Less or equal      | `x <= y`      |

```java
int a = 10, b = 20;
System.out.println(a < b);  // true
```

---

## 🧠 09 - Logical Operators

Used to combine multiple conditions:

| Operator | Meaning       | Example                  |
|----------|---------------|--------------------------|
| `&&`     | Logical AND   | `x > 10 && x < 20`       |
| `||`     | Logical OR    | `x < 5 || x > 15`        |
| `!`      | Logical NOT   | `!(x > 10)`              |

```java
int age = 25;
System.out.println(age > 18 && age < 60);  // true
```

---
