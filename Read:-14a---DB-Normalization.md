* Database normalization is a process used to organize a database into tables and columns.  The idea is that a table should be about a specific topic and that and only supporting topics included. By limiting a table to one purpose you reduce the number of duplicate data contained within your database.

* To achieve these objectives, we’ll use some established rules. As you apply these rules, new tables are formed. The progression from unruly to optimized passes through several normal forms.

* The first is to minimize duplicate data, the second is to minimize or avoid data modification issues, and the third is to simplify queries.

  * First Normal Form – The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.

  * Second Normal Form – The table is in first normal form and all the columns depend on the table’s primary key.

  * Third Normal Form – the table is in second normal form and all of its columns are not transitively dependent on the primary key

`Tutorials: https://www.essentialsql.com/category/learn-sqlite/`