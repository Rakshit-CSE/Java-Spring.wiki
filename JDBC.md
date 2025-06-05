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

4. **Create a Statement**  
   JDBC provides three types of statements:

- `Statement`
- `PreparedStatement`
- `CallableStatement`

5. **Execute the Query**  
   Use the statement object to execute SQL queries.

6. **Process the Result**  
   Retrieve and process the results from the executed query.

7. **Close the Connection and Statement**  
   Always close the connection and statement to free resources.

---

![JDBC Workflow](image-1.png)
