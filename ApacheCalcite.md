ApacheCalcite


## Properties 
```java
Properties info = new Properties();
info.setProperty("lex", "JAVA");
```
This line sets a property in the Properties object. The key is "lex", and the value is "JAVA".

In the context of Apache Calcite, the lex property is used to specify the lexical policy, which determines how identifiers (like table names, column names, etc.) are quoted and interpreted. Setting lex to "JAVA" means that Calcite will use Java-like rules for parsing identifiers (e.g., case-sensitive identifiers).


In Apache Calcite, the `Properties` object is used to configure various aspects of the SQL parser and other components. The `lex` property is one of the most commonly used properties, but there are several other properties that can be set to customize the behavior of Calcite. Here are some of the common properties:

1. **`caseSensitive`**: 
   - Determines whether identifiers are case-sensitive.
   - Values: `true` or `false`.
   - Example: `info.setProperty("caseSensitive", "true");`

2. **`quoting`**: 
   - Specifies the quoting style for identifiers.
   - Values: `DOUBLE_QUOTE`, `BACK_QUOTE`, `BRACKET`, etc.
   - Example: `info.setProperty("quoting", "DOUBLE_QUOTE");`

3. **`unquotedCasing`**: 
   - Determines how unquoted identifiers are treated in terms of casing.
   - Values: `TO_UPPER`, `TO_LOWER`, `UNCHANGED`.
   - Example: `info.setProperty("unquotedCasing", "TO_UPPER");`

4. **`quotedCasing`**: 
   - Determines how quoted identifiers are treated in terms of casing.
   - Values: `TO_UPPER`, `TO_LOWER`, `UNCHANGED`.
   - Example: `info.setProperty("quotedCasing", "UNCHANGED");`

5. **`conformance`**: 
   - Specifies the SQL conformance level (e.g., SQL standard compliance).
   - Values: `DEFAULT`, `STRICT_92`, `STRICT_99`, `PRAGMATIC_99`, `ORACLE_10`, `SQL_SERVER_2008`, etc.
   - Example: `info.setProperty("conformance", "STRICT_99");`

6. **`parserFactory`**: 
   - Specifies the factory class for creating the SQL parser.
   - Values: Fully qualified class name of the parser factory.
   - Example: `info.setProperty("parserFactory", "org.apache.calcite.sql.parser.impl.SqlParserImplFactory");`

7. **`fun`**: 
   - Specifies the initial catalog to use.
   - Values: Catalog name.
   - Example: `info.setProperty("fun", "my_catalog");`

8. **`model`**: 
   - Specifies the path to the model file (JSON or YAML) that defines the schema.
   - Values: Path to the model file.
   - Example: `info.setProperty("model", "path/to/model.json");`

9. **`typeSystem`**: 
   - Specifies the type system to use.
   - Values: Fully qualified class name of the type system.
   - Example: `info.setProperty("typeSystem", "org.apache.calcite.rel.type.DelegatingTypeSystem");`

10. **`timeZone`**: 
    - Specifies the time zone to use for date/time operations.
    - Values: Time zone ID (e.g., "UTC", "America/New_York").
    - Example: `info.setProperty("timeZone", "UTC");`

11. **`locale`**: 
    - Specifies the locale to use for string comparisons and other locale-sensitive operations.
    - Values: Locale string (e.g., "en_US", "fr_FR").
    - Example: `info.setProperty("locale", "en_US");`

12. **`defaultNullCollation`**: 
    - Specifies how NULL values are sorted in ORDER BY clauses.
    - Values: `FIRST`, `LAST`, `HIGH`, `LOW`.
    - Example: `info.setProperty("defaultNullCollation", "LAST");`

13. **`forceDecorrelate`**: 
    - Forces decorrelation of subqueries.
    - Values: `true` or `false`.
    - Example: `info.setProperty("forceDecorrelate", "true");`

14. **`materializationsEnabled`**: 
    - Enables or disables the use of materialized views.
    - Values: `true` or `false`.
    - Example: `info.setProperty("materializationsEnabled", "true");`

15. **`createMaterializations`**: 
    - Allows the creation of materialized views.
    - Values: `true` or `false`.
    - Example: `info.setProperty("createMaterializations", "true");`

These properties can be set in the `Properties` object passed to Calcite's configuration methods, such as when creating a `SqlParser` or `FrameworkConfig`. The exact set of properties you need to set will depend on your specific use case and requirements.


## Adapters
Apache Calcite provides ready-made [adapters](https://calcite.apache.org/docs/adapter.html) to integrate with third-party data sources, including [Cassandra](https://www.baeldung.com/cassandra-with-java), [Elasticsearch](https://www.baeldung.com/elasticsearch-java), [MongoDB](https://www.baeldung.com/java-mongodb), to name a few

The Apache Calcite adapters provide classes, such as [ElasticsearchSchemaFactory](https://calcite.apache.org/javadocAggregate/org/apache/calcite/adapter/elasticsearch/ElasticsearchSchemaFactory.html), [MongoSchemaFactory](https://calcite.apache.org/javadocAggregate/org/apache/calcite/adapter/mongodb/MongoSchemaFactory.html), [FileSchemaFactory](https://calcite.apache.org/javadocAggregate/org/apache/calcite/adapter/file/FileSchemaFactory.html), implementing the interface [SchemaFactory](https://calcite.apache.org/javadocAggregate/org/apache/calcite/schema/SchemaFactory.html). The SchemaFactory helps connect the underlying data sources in a unified manner by creating a virtual [Schema](https://calcite.apache.org/javadocAggregate/org/apache/calcite/schema/Schema.html) defined in a [JSON/YAML model file](https://calcite.apache.org/docs/model.html).


### Custom Adapters

Calcite allows you to create custom table adapters to read data from various sources. You can implement a custom adapter that reads CSV files from S3 using the AWS SDK for Java.

Steps:
Use the AWS SDK for Java (aws-java-sdk-s3) to interact with S3 and read the CSV file.
Implement a TableFactory or Table interface in Calcite to expose the CSV data as a table.
Parse the CSV file and convert it into Calcite's relational data model (e.g., Enumerable or ScannableTable).



Connection connection = DriverManager.getConnection("jdbc:calcite:",info);