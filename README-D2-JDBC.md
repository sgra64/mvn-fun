<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->
<!-- A1 (SE-2)
-->
# D2: *Database* Access with *JDBC*

<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

This section demonstates the use of database access in *Java* using the
[*JDBC (Java Database Connectivity) interface*](https://en.wikipedia.org/wiki/Java_Database_Connectivity).

Steps:

1. [*QueryRunner.java* for Running *JDBC Queries*](#1-queryrunnerjava-for-running-jdbc-queries)

1. [*Join* - Query with *JDBC*](#2-join---query-with-jdbc)

1. [The *DAO* / *DTO* Pattern](#3-the-dao--dto-pattern)


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;
---
## 1. *QueryRunner.java* for Running *JDBC Queries*

Use the project of the previous task D:

1. Create a new branch `jdbc` and

1. a new package `de.jdbc` on that branch.

1. Add the component class *QueryRunner.java* to the package (see below),

1. add component class *TableFormatter.java* (see below):

1. add the invocation to the *main()* function in *App.java*:
    ```java
    public static void main(String[] args) {
        System.out.println("Hello Freerider!");

        QueryRunner qr = QueryRunner.getInstance();
        qr.runQuery();
    }
    ```


&nbsp;

Component class *QueryRunner.java*:

```java
package de.jdbc;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

/**
 * Class to demonstrate a basic JDBC query.
 */
public class QueryRunner {

    private final String db_url = "jdbc:mysql://localhost:3306/FREERIDER_DB?useSSL=true&serverTimezone=UTC";
    private final String db_user = "root";
    private final String db_password = "";

    private static QueryRunner instance = new QueryRunner();

    private QueryRunner() { }

    public static QueryRunner getInstance() { return instance; }


    final String selectSql = "SELECT ID, MAKE, MODEL, CATEGORY FROM VEHICLE WHERE MAKE = ?";
    // final String insertSql = "INSERT INTO customers (name, balance_eur) VALUES (?, ?)";


    public QueryRunner runQuery() {
        try (Connection conn = DriverManager.getConnection(db_url, db_user, db_password)) {

            TableFormatter tf = new TableFormatter(6, "ID{R,int}", 10, "MAKE", 20, "MODEL").header();
            // 
            // 2. Query with PreparedStatement and ResultSet
            try (PreparedStatement selectStmt = conn.prepareStatement(selectSql)) {
                selectStmt.setString(1, "BMW");

                try (ResultSet rs = selectStmt.executeQuery()) {
                    while (rs.next()) {
                        long id = rs.getLong("ID");
                        String make = rs.getString("MAKE");
                        String model = rs.getString("MODEL");
                        // 
                        tf.line(id, make, model);
                    }
                }
            }
            // 3. Print the result table
            tf.hline().print(System.out, true);

            // // 1. Insert / Update with PreparedStatement
            // try (PreparedStatement insertStmt = conn.prepareStatement(insertSql)) {
            //     insertStmt.setString(1, "Ada Lovelace");
            //     insertStmt.setBigDecimal(2, new java.math.BigDecimal("12.50"));
            //     int rowsInserted = insertStmt.executeUpdate();
            //     System.out.println("Inserted rows: " + rowsInserted);
            // }

        } catch (SQLException e) {
            System.err.println("Database error: " + e.getMessage());
            e.printStackTrace();
        }
        return this;
    }
}
```

Component class *TableFormatter.java*:

```java
package de.jdbc;

import java.util.List;
import java.io.IOException;
import java.io.OutputStream;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;

/**
 * Simple table formatter.
 * Usage: {@code TableFormatter tf = new TableFormatter(6, "ID{R,int}", 10, "MAKE", 20, "MODEL").header();},
 * {@code tf.line(id, make, model);}, {@code tf.hline().print(System.out, true);}
 * <pre>
 * +------+----------+--------------------+
 * |   ID | MAKE     | MODEL              |
 * +------+----------+--------------------+
 * |    5 | BMW      | 320i               |
 * |    6 | BMW      | iX3                |
 * |    7 | BMW      | Z4                 |
 * +------+----------+--------------------+
 * </pre>
 */
public class TableFormatter {

    private record Col(int width, String type, String align, String label) { }

    private final List<Col> columns = new ArrayList<>();
    private final StringBuilder sb = new StringBuilder();
    private final String fmt;

    public TableFormatter(Object... descr) {
        for(int i=2; i < descr.length + 1; i+=2) {
            String type = "String";
            String align = "L";
            String label = (String)descr[i-1];
            String[] spl = label.split("\\{");
            if(spl.length > 1) {
                label = spl[0].trim();
                align = spl[1].trim().substring(0, 1);
                type = spl[1].contains("int")? "int" : type;
            }
            columns.add(new Col((int)descr[i-2], type, align, label));
        }
        sb.append("|");
        columns.forEach(c -> {
            var t = c.type().equals("int")? "d" : "s";
            if(c.align().equals("L")) {
                sb.append(String.format(" %%-%d%s |", c.width()-2, t));
            } else {
                sb.append(String.format(" %%%d%s |", c.width()-2, t));
            }
        });
        this.fmt = sb.append("%n").toString();
        sb.setLength(0);
    }

    public TableFormatter line(Object... args) {
        sb.append(String.format(fmt, args));
        return this;
    }

    public TableFormatter hline() {
        columns.forEach(c -> sb.append("+").append("-".repeat(c.width())));
        sb.append("+\n");
        return this;
    }

    public TableFormatter header() {
        hline();
        columns.forEach(c -> {
            var label = c.label();
            var fill = " ".repeat(Math.max(0, c.width() - label.length() - 1));
            if(c.align.equals("L")) {
                sb.append("| ").append(label).append(fill);
            } else {
                sb.append("|").append(fill).append(label).append(" ");
            }
        });
        sb.append("|\n");
        return hline();
    }

    public void print(OutputStream os, boolean... reset) {
        try {
            os.write(toString(reset).getBytes(StandardCharsets.UTF_8));
            os.flush(); // do not close System.out in a try-with-resources block
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    public String toString(boolean... reset) {
        var str = sb.toString();
        if(reset.length > 0 && reset[0]) {
            sb.setLength(0);
        }
        return str;
    }
}
```


&nbsp;

Compile the project:

```sh
compile
```
```
compiling 3 source files...
```

Next, try to run the project. This causes an exception:

```sh
run
```
```
Database error: No suitable driver found for jdbc:mysql://localhost:3306/FREERID
ER_DB?useSSL=true&serverTimezone=UTC
java.sql.SQLException: No suitable driver found for jdbc:mysql://localhost:3306/
FREERIDER_DB?useSSL=true&serverTimezone=UTC
        at java.sql/java.sql.DriverManager.getConnection(DriverManager.java:638)
        at java.sql/java.sql.DriverManager.getConnection(DriverManager.java:199)
        at de.jdbc.QueryRunner.runQuery(QueryRunner.java:30)
        at de.jdbc.App.main(App.java:17)
```

Try to figure out what the problem is and fix the problem.

```sh
run
```

*QuerRunner* now executes the query and returns the result table:

```sql
SELECT ID, MAKE, MODEL, CATEGORY FROM VEHICLE WHERE MAKE = "BMW"
```

```
Hello Freerider!
+------+----------+--------------------+
|   ID | MAKE     | MODEL              |
+------+----------+--------------------+
|    5 | BMW      | 320i               |
|    6 | BMW      | iX3                |
|    7 | BMW      | Z4                 |
|    8 | BMW      | R 1250 GS          |
|   44 | BMW      | i4                 |
|   45 | BMW      | X1                 |
|   46 | BMW      | F 900 R            |
|   72 | BMW      | 320i               |
|   73 | BMW      | iX3                |
|   74 | BMW      | Z4                 |
|   75 | BMW      | R 1250 GS          |
|  109 | BMW      | i4                 |
|  110 | BMW      | X1                 |
|  111 | BMW      | F 900 R            |
|  122 | BMW      | 320i               |
|  137 | BMW      | R 1250 GS          |
|  140 | BMW      | 320i               |
+------+----------+--------------------+
```

Commit the code with message: `add QueryRunner.java, TableFormatter.java`


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;
---
## 2. *Join* - Query with *JDBC*

Implement another query in method: *runQuery_2()* that outputs the table from
the [*prior task C2(b)*](https://github.com/sgra64/db-freerider/blob/db-build/README-C2b.md)
of reservations of more than 5 days duration:

```
+-----------------+----------+----------------+----------------+----------------+------+
| NAME            | FAHRZEUG | MODELL         | AUSLEIHE AM    | RUECKGABE AM   | TAGE |
+-----------------+----------+----------------+----------------+----------------+------+
| Jule Ziegler    | Ford     | Focus          | 21.12.26 14:25 | 02.01.27 18:10 |   12 |
| Marlon Engel    | Ford     | Mustang        | 22.12.26 08:30 | 02.01.27 10:40 |   11 |
| Carolin Frank   | Skoda    | Enyaq          | 27.12.26 13:15 | 04.01.27 16:30 |    8 |
| Sina Roth       | Opel     | Zafira Life    | 29.12.26 11:50 | 05.01.27 14:45 |    7 |
| Levi Scholz     | Kia      | Sportage       | 20.12.26 09:10 | 26.12.26 12:00 |    6 |
| Lotta Baumann   | Ford     | Transit Custom | 23.12.26 12:05 | 29.12.26 15:20 |    6 |
| Moritz Bergmann | Opel     | Astra          | 28.12.26 08:20 | 03.01.27 11:00 |    6 |
| Ferdinand Beck  | Mazda    | MX-5           | 30.12.26 14:10 | 05.01.27 17:20 |    6 |
+-----------------+----------+----------------+----------------+----------------+------+
```


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;
---
## 3. The *DAO* / *DTO* Pattern

Understand the
[*Data Access Object (DAO) Pattern*](https://www.geeksforgeeks.org/system-design/data-access-object-pattern/).

A *Data Access Object (DAO)* class encapsulates *queries* used with a database.

A *Data Transfer Object (DTO)* class maps the lines of the *ResultSet* into objects.
A class can be defined for the example above that maps the attributes of the *ResultSet*
columns:

- column: *NAME*  `-->` attribute *name* of *Java-type* `String`,

- column: *FAHRZEUG* `-->` attribute *vehicle* of *Java-type* `String`,

- column: *MODELL* `-->` attribute *model* of *Java-type* `String`,

- column: *AUSLEIHE_AM* `-->` attribute *start* of *Java-type* `LocalDateTime `,

- column: *RUECKGABE_AM* `-->` attribute *end* of *Java-type* `LocalDateTime ` and

- column: *TAGE* `-->` attribute ** of *Java-type* `int`.

The class to be defined for capturing rows of the *ResultSet* is also called a
class of a
[*Data Access Object (DAO)*](https://www.geeksforgeeks.org/system-design/data-access-object-pattern/).

Steps:

1. Create a *DTO* class for the table from section 2.

1. Create a *DAO* class with a method for the query.

1. Integrate code such that it produces the table using the *DAO* pattern
    (you may use AI, e.g. with *"give me an example of the DAO / DTO pattern for*
    *accessing a customer table over plain JDBC."*).

Run the code:

```
+-----------------+----------+----------------+----------------+----------------+------+
| NAME            | FAHRZEUG | MODELL         | AUSLEIHE AM    | RUECKGABE AM   | TAGE |
+-----------------+----------+----------------+----------------+----------------+------+
| Jule Ziegler    | Ford     | Focus          | 21.12.26 14:25 | 02.01.27 18:10 |   12 |
| Marlon Engel    | Ford     | Mustang        | 22.12.26 08:30 | 02.01.27 10:40 |   11 |
| Carolin Frank   | Skoda    | Enyaq          | 27.12.26 13:15 | 04.01.27 16:30 |    8 |
| Sina Roth       | Opel     | Zafira Life    | 29.12.26 11:50 | 05.01.27 14:45 |    7 |
| Levi Scholz     | Kia      | Sportage       | 20.12.26 09:10 | 26.12.26 12:00 |    6 |
| Lotta Baumann   | Ford     | Transit Custom | 23.12.26 12:05 | 29.12.26 15:20 |    6 |
| Moritz Bergmann | Opel     | Astra          | 28.12.26 08:20 | 03.01.27 11:00 |    6 |
| Ferdinand Beck  | Mazda    | MX-5           | 30.12.26 14:10 | 05.01.27 17:20 |    6 |
+-----------------+----------+----------------+----------------+----------------+------+
```

Build another query using the same *DAO* class:


```sql
select
    c.NAME,
    v.MAKE AS "FAHRZEUG",
    v.MODEL AS "MODELL",
    DATE_FORMAT(r.BEGIN, '%d.%m.%y %H:%i') AS "AUSLEIHE AM"
from CUSTOMER c, VEHICLE v, RESERVATION r
where
    r.ID = c.ID AND
    r.ID = v.ID
    LIMIT 10;
```

producing table:

```
+------------------+---------------+-----------+----------------+
| NAME             | FAHRZEUG      | MODELL    | AUSLEIHE AM    |
+------------------+---------------+-----------+----------------+
| Lukas Weber      | Volkswagen    | Golf      | 01.11.26 08:00 |
| Hannah Becker    | Volkswagen    | ID.3      | 01.11.26 09:30 |
| Jonas Hoffmann   | Volkswagen    | Tiguan    | 02.11.26 10:00 |
| Mia Schäfer      | Volkswagen    | Multivan  | 02.11.26 14:00 |
| Leon Koch        | BMW           | 320i      | 03.11.26 07:30 |
| Emma Bauer       | BMW           | iX3       | 03.11.26 11:00 |
| Finn Richter     | BMW           | Z4        | 04.11.26 08:45 |
| Sofia Klein      | BMW           | R 1250 GS | 04.11.26 12:15 |
| Noah Wolf        | Mercedes-Benz | C 200     | 05.11.26 09:00 |
| Emilia Schröder  | Mercedes-Benz | EQA       | 05.11.26 15:00 |
+------------------+---------------+-----------+----------------+
```

Commit the code with message: `migration to DAO pattern`.

