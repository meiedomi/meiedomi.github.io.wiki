* A SQL Server **schema** is simply container of objects, such as tables, stored procedures, etc.
* A database **role** is a group of principals, such as windows logins, sql server users, etc.
* A **login** is per database server instance, and it can be linked to one or many database users.
* This link actually works out-of-the-box, e.g. on DB restore, if the internal UID of the login matches the one of the target DB instance. But if the BAK is created in one DB instance and restored in another, it will not work because SQL Server used always different internal UIDs.
* A database **user** is per database instance, and it may be a standalone user or linked with a login.
* All database objects that are securable can have an owner. An owner grants unlimited permissions implicitly. It is useful that every object has a clearly defined single owner, to ensure that users cannot lock themselves out of access.
* Some pre-defined roles cannot be used as the owner of a securable, like `db_datawriter`.

Resources:
* Regarding application roles: https://stackoverflow.com/questions/31038943/when-to-use-an-application-role-in-a-database