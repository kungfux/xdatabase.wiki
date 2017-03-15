# XDatabase

XDatabase provides unified methods to interact with various databases. It allows to test and establish a connection to the databases and perform select and update queries. In addition, XDatabase contains a set of methods to work with binary data and images stored in the database.

## Supported databases
* SQLite
* MySql
* MS Access (.mdb)

## Features

* Select data as Table, Column, Row or a single Cell
> var xQuery = new XQuery(XDatabaseType.Sqlite) { ConnectionString = "Data Source=:memory:" };
> var result = xQuery.SelectCell<string>("select 'asd';");

* 