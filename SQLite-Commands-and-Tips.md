SQLite is multi-platform, lightweight database management system.  All the data, and meta-data is stored in a single file, thus making it very portable and useful in single-user applications, and as a database backend in development environments.  Here are some tips on some common commands.

## Open/Create a Database

    $ sqlite3 database_file.db

If the file does not exist, then sqlite will create it, otherwise, it will open it.

## Execute a query against a database 

    $ sqlite3 database_file.db "select * from table"

If you want to make the response easier to read then, add the '-csv' '-header' options. For example:

    $ sqlite3 -csv -header database_file.db "select * from table"

To create a csv file, use the above example and redirect the output to a file.

## Inside the SQLite Environment

SQLite provides a command-line environment with a minimal user interface.  This can be useful during development and troubleshooting a higher-level application built on top of sqlite.

All commands (but not queries) inside SQLite start with a '.' (period).  Queries are entered using standard syntax, and are terminated with a ';' (semi-colon).

## Formatting Query Output 

You can specify the format of results inside the SQLite environment. For Example:

    sqlite> .mode columns
    sqlite> .headers on

## Creating tables

    sqlite> create table foo 
    (
        id integer primary key, 
        bar text
    );

## Listing Databases and Tables

To view all Databases 

    sqlite> .databases

To view all Tables

    sqlite> .tables

## Dump/Export Database information

    sqlite> .output /path/foo.sql

or

    sqlite> .dump

## Read/Execute file with SQL statements  

    sqlite> .read /path/foo.sql

## Leave the SQLite command line environment

    sqlite> .quit

## Get Help

    sqlite> .help

This will list all commands with an explanation of what they do.