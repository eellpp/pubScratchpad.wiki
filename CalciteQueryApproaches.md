calcite is a database without a storage layer

## JDBC Driver

### **How Does Calcite’s JDBC Driver Work?**
Apache Calcite provides an **embedded JDBC driver** that works **entirely in-memory**. Instead of connecting to an external database, it:
1. **Maps SQL queries to an in-memory schema** (tables, views, or structured data like CSV/JSON).
2. **Uses its query optimizer and execution engine** to process the SQL.
3. **Returns results like a normal JDBC driver**.

🔹 This allows you to use **standard JDBC APIs (`Connection`, `PreparedStatement`, `ResultSet`)**, just like you would with a traditional database.

---

### **Example: Running a PreparedStatement on an In-Memory Table**
Here’s how Calcite lets you run SQL queries using **JDBC APIs without a database**:

#### **1️⃣ Define an In-Memory Schema**
```java
SchemaPlus rootSchema = Frameworks.createRootSchema(true);
MemorySchema employeesSchema = new MemorySchema();
rootSchema.add("EMPLOYEES", employeesSchema);
```

🔹 Here, `MemorySchema` is a **custom in-memory schema** (you can use JSON, CSV, or programmatically added tables).

#### **2️⃣ Register Calcite’s JDBC Driver**
```java
Properties info = new Properties();
info.setProperty("model", "path/to/model.json");  // Schema definition file
Connection connection = DriverManager.getConnection("jdbc:calcite:", info);
```
🔹 The `"jdbc:calcite:"` driver **does not need a database**—it simply maps SQL queries to Calcite's internal execution engine.

#### **3️⃣ Use `PreparedStatement` Like a Regular Database**
```java
PreparedStatement stmt = connection.prepareStatement("SELECT * FROM EMPLOYEES WHERE ID = ?");
stmt.setInt(1, 101);

ResultSet rs = stmt.executeQuery();
while (rs.next()) {
    System.out.println(rs.getInt("ID") + " - " + rs.getString("NAME"));
}
```
🔹 Even though there’s **no real database**, Calcite’s built-in **SQL parser, optimizer, and executor** run the query on the in-memory schema.

---

### **🔍 How Is This Possible?**
1. **Calcite Parses SQL:**  
   - It translates the SQL into an internal relational algebra (`RelNode`).

2. **Optimizes Execution Plan:**  
   - Uses **rule-based transformations** for efficient query execution.

3. **Executes on the In-Memory Schema:**  
   - Uses **Enumerable execution** instead of calling a database engine.

4. **Returns JDBC-Style `ResultSet`:**  
   - Makes the execution feel like a real database query.

---

### **📌 Key Takeaways**
✅ **Yes, Apache Calcite includes a built-in JDBC driver.**  
✅ **It allows you to run SQL queries without an external database.**  
✅ **Calcite translates SQL into relational algebra and executes it in-memory.**  
✅ **You can use standard `PreparedStatement`, `ResultSet`, and other JDBC APIs.**  
✅ **Great for embedding SQL-like querying in applications without a real database.**  


## PreCompiled Query Approach 
