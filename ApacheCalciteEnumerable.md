[Enumerable Interface](https://github.com/apache/calcite/blob/main/linq4j/src/main/java/org/apache/calcite/linq4j/Enumerable.java)

Exposes the enumerator, which supports a simple iteration over a collection

>> public interface Enumerable<T> extends RawEnumerable<T>, Iterable<T>, ExtendedEnumerable<T>


- `Enumerable<T>` is **Calcite's equivalent of a relational iterator**, inspired by .NET's **LINQ Enumerable**.
- It allows **row-by-row or batch execution** of relational queries.
- It is **fully in-memory**, meaning it operates on Java collections instead of a database.

#### **Example: Query Execution in `Enumerable`**
```java
Enumerable<Object[]> result = EnumerableInterpretable.toEnumerable(optimizedPlan);

for (Object[] row : result) {
    System.out.println(Arrays.toString(row));
}
```
- **Here, `result` is an `Enumerable` that executes the query in memory, without a database.**  
- **Each row is represented as an `Object[]`, just like a SQL row.**

---

# ** How Does the `Enumerable` Runtime Work?**
Calcite **translates SQL queries into Java-based `Enumerable` expressions**, which are then **executed dynamically**.

#### **Execution Flow**
1️⃣ **SQL Parsing & Logical Plan Generation**  
   - SQL query is converted into a **RelNode (Relational Algebra Expression).**  
   - No actual data is accessed yet.

2️⃣ **Optimization**  
   - Logical optimizations (e.g., predicate pushdown, projections).  
   - Conversion to a physical plan using **Enumerable operators**.

3️⃣ **Execution Using `EnumerableRel` (Calcite’s Physical Execution Plan)**  
   - The final execution plan consists of **Enumerable-based operations** (e.g., filtering, sorting, aggregations).  
   - These operations are **executed in-memory** using Java.

---

# **What Does This Mean in Practice?**
#### **1. Queries Run in Java, Without a Database**
Unlike traditional databases that execute queries using a disk-based engine, Calcite:
- **Executes directly in memory** using Java’s `Enumerable` API.
- **Processes data using function-style operations** (like Java Streams).

#### **2. Query Execution is Lazy (Row-by-Row or Batch)**
- `Enumerable<Object[]>` **fetches rows lazily**.
- This prevents loading **the entire dataset into memory at once**.

#### **3. Supports Efficient Query Execution Without JDBC**
- You don’t need a **database engine**—Calcite executes queries **in-memory**.
- Works well for **structured data in JSON, CSV, or programmatically defined tables**.

---

# **4️⃣ Example: SQL Query Execution Using `EnumerableRel`**
Consider this SQL query:
```sql
SELECT name, salary FROM employees WHERE salary > 50000;
```
### **Step 1: Convert SQL to `RelNode`**
Calcite first parses and optimizes it into a **relational algebra expression** (`RelNode`):
```
LogicalProject(name, salary)
  LogicalFilter(condition=[salary > 50000])
    LogicalTableScan(table=[employees])
```
No data is accessed yet—Calcite is still **building the execution plan**.

### **Step 2: Convert `RelNode` to `EnumerableRel`**
Calcite converts it into an `EnumerableRel` physical plan, which uses Java iterators:
```
EnumerableProject(name, salary)
  EnumerableFilter(condition=[salary > 50000])
    EnumerableTableScan(table=[employees])
```
Here, `EnumerableFilter` and `EnumerableTableScan` **process rows in-memory**.

### **Step 3: Execute the Query Using `Enumerable`**
```java
Enumerable<Object[]> result = EnumerableInterpretable.toEnumerable(optimizedPlan);

for (Object[] row : result) {
    System.out.println(Arrays.toString(row));
}
```
This code **lazily fetches** rows and applies the `WHERE` and `SELECT` filters dynamically.

---

# ** How is This Different from a Traditional Database Runtime?**
| Feature | **Calcite Enumerable Runtime** | **Traditional Database (PostgreSQL, MySQL)** |
|---------|--------------------------|--------------------------|
| **Execution Model** | **Java-based in-memory execution** | **Disk-based execution engine** |
| **Optimization** | Rule-based optimization (RBO) | Cost-based optimization (CBO) |
| **Data Access** | Operates on Java collections, in-memory tables | Reads from disk-based tables |
| **Laziness** | Fetches rows lazily (`Enumerable.next()`) | Uses disk buffers, indexes, or materialized execution |
| **Use Case** | Query execution on **CSV, JSON, in-memory collections** | Traditional **relational databases** |

---

# ** When Should You Use Calcite’s Enumerable Runtime?**

**Best for:**
- **In-memory analytics** on structured data (CSV, JSON, Parquet, Java collections).
- **Embedding SQL-like query capabilities** inside Java applications.
- **Querying without a database** (Calcite acts as a SQL engine).

**Not ideal for:**
- Very **large datasets** that don’t fit in memory (because `Enumerable` is in-memory).
- **Transactional workloads** (Calcite is not an OLTP database).

---

## **🚀 Summary**
✅ **Calcite's runtime is based on `Enumerable`, meaning it executes queries in-memory using Java.**  
✅ **It allows SQL-like operations without a database, using function-style execution.**  
✅ **This makes it ideal for embedded analytics, querying in-memory structures, and working with non-database sources.**  
✅ **It does not store data—it only processes structured data when needed.**

