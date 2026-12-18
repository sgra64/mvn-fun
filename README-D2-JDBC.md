<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->
<!-- A1 (SE-2)
-->
# D2: *Database* Access with *JDBC*

<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

This section demonstates the use of database access in *Java* using the
[*JDBC (Java Database Connectivity) interface*](https://en.wikipedia.org/wiki/Java_Database_Connectivity).

Create a package `de.jdbc` and add a singleton component class *QueryRunner.java* to the project and add the
invocation to *main()*:

```java
public static void main(String[] args) {
    System.out.println("Hello Freerider!");

    QueryRunner qr = QueryRunner.getInstance();
    qr.runQuery();
}
```

Add the *QueryRunner.java* class:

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

Add class *TableFormatter.java*:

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

Compile the project (works):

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
