# JDBC - Java Database Connectivity

Java Database Connectivity (JDBC) is a standard API for connecting Java applications to databases. Follow these 7 steps to establish a connection:

## Steps to Connect Java Application with Database

1. **Import the Package**  
   Import the required package: `java.sql.*`.

2. **Load and Register the Driver**  
   Use the MySQL connector driver: `com.mysql.jdbc.Driver`.  
   To register the driver, use the method:

```java
Class.forName("com.mysql.jdbc.Driver");
```

3. **Establish the Connection**  
   Instantiate the `Connection` interface to establish a connection.
   It is done using getConnection() method (which is static method from DriverManager Class).
   The method takes three parameters: the URL of the database, the username, and the password.
   The URL is in the format: `jdbc:mysql://localhost:3306/database_name`
   The database name is the name of the database you want to connect to.
   The username and password are the credentials to access the database.

4. **Create a Statement**  
   JDBC provides three types of statements:

- `Statement`
- `PreparedStatement`
- `CallableStatement`

  We create an object of `Statement`. Since `Statement` is an interface, we use the `createStatement()` method of the `Connection` object to instantiate it.

  ```java
  Statement statement = connection.createStatement();
  ```

5. **Execute the Query**  
   Use the statement object to execute SQL queries.
   The `executeQuery()` method is used to execute a SELECT query.
   The `executeUpdate()` method is used to execute an INSERT, UPDATE, or DELETE query.
   The `execute()` method is used to execute any type of query.
   The result of the query is stored in a `ResultSet` object.
   The `ResultSet` object is used to traverse the result set and retrieve the data.

6. **Process the Result**  
   Retrieve and process the results from the executed query.
   The `ResultSet` object provides methods to navigate through the result set and retrieve the data.
   The `next()` method is used to move the cursor to the next row in the result set
   The `getInt()`, `getString()`, `getDouble()`, etc. methods are used
   to retrieve the data from the current row.

7. **Close the Connection and Statement**  
   Always close the connection and statement to free resources.
   The `close()` method is used to close the result set, statement, and connection objects to
   free up the resources.

---

![JDBC Workflow](image-1.png)

## JDBC Code Example

Below is an example of a Java program that demonstrates the steps to connect a Java application with a database using JDBC:

```java
package Connecting_JDBC;
import java.sql.*;

/*
 * 1. Import --> java.sql
 * 2. Load and register the driver
 * 3. Establish connection
 * 4. Create a statement
 * 5. Execute the query
 * 6. Process the result
 * 7. Close
 */

// DAO -> Data Access Object

public class Steps_to_Connect {

  public static void main(String[] args) throws Exception {
    // Load the driver
    Class.forName("com.mysql.cj.jdbc.Driver"); // Load the driver

    // Establish the connection
    String url = "jdbc:mysql://localhost:3306/sql_tester";
    String username = "root";
    String password = "";

    Connection con = DriverManager.getConnection(url, username, password);

    // Example 1: Using Statement to execute a SELECT query
    // Statement st = con.createStatement();
    // String query = "select name from students where userid=2;";
    // ResultSet rs = st.executeQuery(query);
    // rs.next();
    // System.out.println(rs.getString("name"));

    // Example 2: Using Statement to execute a SELECT query for all rows
    // String query = "select * from students;";
    // ResultSet rs = st.executeQuery(query);
    // while (rs.next()) {
    //   String userData = rs.getInt(1) + " : " + rs.getString(2);
    //   System.out.println(userData);
    // }

    // Example 3: Using Statement to execute an INSERT query
    // String query = "insert into students values (6, 'Rohan');";
    // int count = st.executeUpdate(query);
    // System.out.println(count + " row affected");

    // Example 4: Using PreparedStatement to execute an INSERT query
    int userid = 8;
    String name = "Mohit";
    String query = "insert into students values (?, ?)";
    PreparedStatement st = con.prepareStatement(query);
    st.setInt(1, userid);
    st.setString(2, name);
    int count = st.executeUpdate();
    System.out.println(count + " row affected");

    // Close the resources
    st.close();
    con.close();
  }
}
```

## DAO Architecture Example

Below is an example of implementing the DAO (Data Access Object) architecture in Java using JDBC:

```java
package JDBC_DAO;
import java.sql.*;

public class JDBC_DAO_Demo {

  public static void main(String[] args) {
    StudentDAO dao = new StudentDAO();
    dao.connect();

    // Example: Adding a new student
    Student s2 = new Student();
    s2.userid = 9;
    s2.name = "Surya";
    dao.addStudent(s2);

    // Example: Retrieving a student by ID
    // Student s1 = dao.getStudent(5);
    // System.out.println(s1.name);
  }
}

class StudentDAO {
  Connection con = null;

  // Method to establish a connection
  public void connect() {
    try {
      Class.forName("com.mysql.cj.jdbc.Driver");
      con = DriverManager.getConnection("jdbc:mysql://localhost/sql_tester", "root", "password");
    } catch (Exception e) {
      System.out.println(e);
    }
  }

  // Method to retrieve a student by ID
  public Student getStudent(int userid) {
    try {
      String query = "select name from students where userid=" + userid;
      Student s = new Student();
      s.userid = userid;

      Statement st = con.createStatement();
      ResultSet rs = st.executeQuery(query);
      if (rs.next()) {
        s.name = rs.getString(1);
      }
      return s;
    } catch (Exception e) {
      System.out.println(e);
    }
    return null;
  }

  // Method to add a new student
  public void addStudent(Student s) {
    String query = "insert into students values (?, ?)";
    try {
      PreparedStatement pst = con.prepareStatement(query);
      pst.setInt(1, s.userid);
      pst.setString(2, s.name);
      pst.executeUpdate();
    } catch (Exception e) {
      System.out.println(e);
    }
  }
}

class Student {
  int userid;
  String name;
}
```

### Explanation of the Code

1. **JDBC_DAO_Demo Class**  
   This is the main class where the `StudentDAO` object is created and used to interact with the database.

2. **StudentDAO Class**  
   This class contains methods to connect to the database, retrieve a student by ID, and add a new student.

   - `connect()`: Establishes a connection to the database.
   - `getStudent(int userid)`: Retrieves a student's details based on their user ID.
   - `addStudent(Student s)`: Adds a new student to the database.

3. **Student Class**  
   This is a simple POJO (Plain Old Java Object) class that represents the `Student` entity with `userid` and `name` fields.

### Benefits of DAO Architecture

- Separation of concerns: Business logic is separated from database operations.
- Reusability: DAO methods can be reused across different parts of the application.
- Maintainability: Changes in database logic can be made in the DAO layer without affecting other parts of the application.
- Scalability: Easy to extend for additional database operations.
