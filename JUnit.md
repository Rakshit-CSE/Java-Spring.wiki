# Java-Spring Wiki: JUnit

---

## 📘 JUnit5: Overview

JUnit5 follows a structured approach to testing:

1. **Prepare**: Set up the test environment and write test methods.
2. **Provide Input**: Supply the necessary testing inputs.
3. **Run the Test**: Execute the test cases.
4. **Expected Output**: Define the expected results.
5. **Assertion**: Verify the actual results against the expected output.
6. **Report Results**: Notify the developer if the test passes or fails.

---

## 🏗️ JUnit5 Architecture

JUnit5 is a complete redesign, consisting of three main modules:

- **🧪 JUnit Platform**: The foundation for running test cases, providing no execution context or test runner.
- **⚙️ JUnit Jupiter**: The new programming model, including assertions and annotations for testing.
- **🔄 JUnit Vintage**: Legacy support for running JUnit4 test cases within JUnit5.

![JUnit5 Architecture](image.png)

---

## ✍️ Writing Test Cases with Maven

### 1. Create a Maven Project

- Navigate to `File -> New -> Others -> Maven -> Maven Project`.
- Check the box for "Create a simple project" and click `Next`.
- Provide a `groupId` (similar to a package name) and an `artifactId` (project name), then click `Finish`.

### 2. Add Dependencies

- Open the `pom.xml` file and add the required dependencies for JUnit5.

### 3. Write Test Cases

- Navigate to `src/test/java`, right-click, and select `New -> JUnit Test Case`.
- Ensure the package name matches the class package name.
- Run the test file as a JUnit Test.

---

## 📂 Maven Project Structure

A typical Maven project structure includes:

- **`src/main/java`**: Contains the main application code.
- **`src/main/resources`**: Stores resources needed by the application.
- **`src/test/java`**: Contains test cases.
- **`src/test/resources`**: Stores resources required during testing.
- **`pom.xml`**: The Project Object Model file, which includes:
  - **Project Information**: Group ID, Artifact ID, Version, and Packaging type.
  - **Dependencies**: Libraries or frameworks required for the project.
  - **Build Configuration**: Plugins and goals for building the project.
  - **Repositories**: Locations to fetch dependencies.
  - **Profiles**: Custom configurations for different environments.

The `pom.xml` file is essential for managing the project's build lifecycle and dependencies.

---

## 🧪 JUnit5: Key Features

### Annotations

- **`@Test`**: Marks a method as a test case.
  - The visibility of `@Test` annotated methods can be `public`, `protected`, or default.
  - Informs the test engine about the methods to execute.

- **`@BeforeEach`**:  
  - Executed **before each test method** in the current test class.
  - Used to set up test data or initialize resources.
  - Example: Opening a database connection or initializing mock objects.

- **`@AfterEach`**:  
  - Executed **after each test method** in the current test class.
  - Used to clean up resources or reset states.
  - Example: Closing a database connection or clearing temporary data.

- **`@BeforeAll`**:  
  - Executed **before all test methods** in the current test class.
  - Used to set up shared resources or perform initialization tasks.
  - Example: Initializing a database or setting up a test environment.

- **`@AfterAll`**:  
  - Executed **after all test methods** in the current test class.
  - Used to clean up shared resources or perform finalization tasks.
  - Example: Closing a database connection or releasing system resources.

### Assertions

- Compare **expected** vs **actual** output:
  - If `expected == actual`: Test case passes.
  - If `expected != actual`: Test case fails.
- Common static methods:
  - `assertEquals(expected, actual)`
  - `assertTrue(condition)`
  - `assertFalse(condition)`
  - `assertArrayEquals(expectedArray, actualArray)`

### Test-Driven Development (TDD)

- Write the test first, then implement the code to pass the test.

---
