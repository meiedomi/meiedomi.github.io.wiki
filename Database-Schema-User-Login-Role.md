* A SQL Server **schema** is simply container of objects, such as tables, stored procedures, etc.
* A database **role** is a group of principals, such as windows logins, sql server users, etc.
* A **login** is per database server instance, and it can be linked to one or many database users.
* A database **user** is per database instance, and it may be a standalone user or linked with a login.
* Almost everything can have an owner, so even roles have owners, which can be other roles etc.
