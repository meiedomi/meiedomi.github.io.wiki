# General Remarks
* A snapshots is a kind of read-only database, so it can be used as a database.
* It works with copy-on-write (CoW) semantics, so creating it is instant while maintaining it is costly, cause every change in the source database needs to trigger a copy to the snapshot.
* The snapshot works on the data pages (8KB) level, so entire pages are copied, not just individual records.
  * It always tries to copy the least amount of pages.
  * Sometimes, it needs to copy the entire table, e.g. when a column is dropped. Otherwise, the data would be lost.
* Not even in the actual query plan is it visible, that a snapshot is used. The feature is completely transparent.
* As a restriction, we cannot restore a database to a snapshot when there are other snapshots present.

# How To
Snapshots cannot be created and/or restored in the SSMS UI. Instead, use the following scripts:

## Create snapshot
```sql
CREATE DATABASE your_database_snapshot
ON (
  NAME = your_database_logical_filename,
  FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Data\your_database_snapshot.ss'
)
AS SNAPSHOT OF your_database;
```
Note: Every database has one or many physical files (.md files or .ss files in case of snapshots) but also logical file names as well as database instance names. All of those are different.

## Restore snapshot
```sql
USE master;
ALTER DATABASE your_database SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
ALTER DATABASE your_database SET MULTI_USER;
RESTORE DATABASE your_database from DATABASE_SNAPSHOT = 'your_database_snapshot';  
```
