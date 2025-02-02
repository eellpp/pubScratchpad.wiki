**Apache Flink** primarily uses **Apache Calcite** for SQL parsing, validation, logical planning, and optimization, but it does not rely on Calcite's execution engine or custom adapters for physical execution. Instead, Flink takes the optimized relational expressions (logical plan) produced by Calcite and translates them into its own **physical execution plan**. Here's a more detailed breakdown of how this works:

---

# 1. **Calcite's Role in Flink**
   - **SQL Parsing and Logical Planning**: Calcite parses SQL queries and generates a logical plan (a tree of relational algebra operators like `Project`, `Filter`, `Join`, etc.).
   - **Optimization**: Calcite applies rule-based optimizations (e.g., predicate pushdown, join reordering) to produce an optimized logical plan.
   - **Relational Expressions**: The output of Calcite is a set of optimized relational expressions, which Flink uses as input for its own physical planning.

---

# 2. **Flink's Role in Physical Execution**
   - **Physical Plan Generation**: Flink takes the optimized logical plan from Calcite and translates it into a **physical execution plan**. This involves mapping Calcite's relational operators (e.g., `Join`, `Aggregate`) to Flink's runtime operators (e.g., `DataStream` or `Table` API operators).
   - **Execution Engine**: Flink has its own runtime engine for executing the physical plan. It does not use Calcite's execution engine or adapters. Instead, Flink's runtime handles the actual computation, state management, and fault tolerance.

---

# 3. **Why Flink Doesn't Use Calcite's Execution Engine**
   - **Streaming vs. Batch**: Calcite is primarily designed for batch processing and relational query optimization. Flink, on the other hand, is a **streaming-first** engine with support for both batch and stream processing. Flink's runtime is optimized for low-latency, stateful, and fault-tolerant stream processing, which is outside Calcite's scope.
   - **Custom Operators**: Flink has its own set of operators and runtime constructs (e.g., windows, watermarks, stateful processing) that are specific to stream processing. These cannot be directly expressed or executed by Calcite.
   - **Performance**: Flink's runtime is highly optimized for distributed execution, and using Calcite's execution engine would introduce unnecessary overhead.

---

# 4. **Flink's Integration with Calcite**
   - **Logical Plan Translation**: Flink uses Calcite's relational algebra as an intermediate representation. The logical plan is optimized by Calcite and then handed off to Flink for physical planning.
   - **Custom Extensions**: Flink extends Calcite with its own rules and operators to support streaming-specific features (e.g., windowed aggregations, temporal joins).
   - **Table API and SQL**: Flink's Table API and SQL interface are built on top of Calcite, but the actual execution is handled by Flink's runtime.

---

# 5. **Example Workflow**
   1. A user submits a SQL query to Flink.
   2. Calcite parses the query and generates a logical plan.
   3. Calcite optimizes the logical plan using its rule-based optimizer.
   4. Flink takes the optimized logical plan and translates it into a physical execution plan (e.g., `DataStream` transformations or `Table` API operations).
   5. Flink's runtime executes the physical plan on the cluster.

---

### Summary
Flink uses Calcite for **SQL parsing, validation, logical planning, and optimization**, but it does not use Calcite's execution engine or adapters. Instead, Flink translates the optimized relational expressions into its own **physical execution plan**, which is then executed by Flink's runtime. This separation allows Flink to leverage Calcite's strengths in query optimization while maintaining full control over the execution of streaming and batch workloads.