## Windows Administration, SQL Server Security, Backup, Restore and Database Refresh

---

# SECTION 1: Windows Server Administration

## 1.1 Domain Controller – Head Quarters

- Domain Controller is used for centralized Windows authentication and administration.
- Active Directory is used to manage:
  - Domain Users
  - Domain Groups
  - Computer Accounts
  - Organizational Units
  - Group Policies

**Administration:**
- Open Active Directory Users and Computers.
- Create new user accounts.
- Create security groups.
- Add users to appropriate groups.

## 1.2 Standalone Windows Server – Branches

- Standalone servers are not necessarily joined to a domain.
- Local accounts and groups are managed through Windows Server.

**Administration:**
- Open Server Manager.
- Access Computer Management.
- Navigate to Local Users and Groups.
- Create local users and groups.
- Assign appropriate permissions.

## 1.3 Windows Server Remote Connections

Training questions:

- How many simultaneous remote connections are allowed on a Windows Server?
- Can 4–5 users connect remotely to the same server?

Important points:

- Windows Server administrative Remote Desktop sessions have a default limit of two simultaneous administrative connections.
- Multiple-user desktop sessions require the appropriate Remote Desktop Services deployment and licensing.
- Remote Desktop configuration depends on the Windows Server edition, licensing and deployment model.

---

# SECTION 2: SQL Server Environment

## 2.1 SQL Server Instances

Training environment:

- Server Name: Hyderabad
- Instance Type: Default Instance

Example:

```text
HYDERABAD
```

## 2.2 SQL DBA Team Members

Example DBA team:

1. Mohd
2. Deepak
3. Praveen
4. Ajay
5. Jyothi

Additional example:

- XYZ – User number 30 in the training list.

## 2.3 Create a Windows Security Group

Group Name:

```text
SQLDBATeam
```

Members:

- Mohd
- Deepak
- Praveen
- Jyothi

Administration:

1. Create the `SQLDBATeam` Windows security group.
2. Add the DBA team members.
3. Open SQL Server Management Studio (SSMS).
4. Create a SQL Server Login for the Windows group.
5. Assign the required SQL Server permissions to the group.

**Important:** Granting permissions to a Windows group avoids managing individual SQL Server logins for every DBA.

---

# SECTION 3: Windows Group Integration with SQL Server

## 3.1 Verify Windows Group Members

Execute:

```sql
EXEC xp_logininfo
    'HYDERABAD\SQLDBATeam',
    'members';
```

Expected output:

| Account Name | Type | Privilege | Mapped Login Name |
|---|---|---|---|
| HYDERABAD\Deepak | user | admin | HYDERABAD\Deepak |
| HYDERABAD\Jyothi | user | admin | HYDERABAD\Jyothi |
| HYDERABAD\Mohd | user | admin | HYDERABAD\Mohd |
| HYDERABAD\Praveen | user | admin | HYDERABAD\Praveen |

The `permission path` column identifies the Windows group through which the user receives access.

Example:

```text
HYDERABAD\SQLDBATeam
```

## 3.2 Important Points

- Create Windows users and groups at the Windows/Active Directory level.
- Create a SQL Server Login for the Windows group.
- Assign appropriate SQL Server permissions to the group.
- Individual members inherit the SQL Server permissions granted through the group.
- Adding or removing a Windows group member does not require creating or dropping individual SQL Server logins.

---

# SECTION 4: SQL Server Security Architecture

## 4.1 Security Components

SQL Server security can be organized into the following layers:

1. Windows-Level Security
2. SQL Server Authentication
3. Server-Level Permissions
4. Database-Level Permissions
5. Object-Level Permissions

## 4.2 Windows-Level Security

Two categories:

- Normal Windows user permissions.
- Windows Administrator permissions.

Examples:

- Remote Desktop access.
- Windows server administration.
- Access to operating system resources.

## 4.3 SQL Server Authentication

SQL Server supports:

1. Windows Authentication.
2. SQL Server Authentication.
3. Mixed Mode Authentication.

### Example: SQL Authentication Failure

Observed error:

```text
Login failed for user 'JohnDev'.

Reason: An attempt to login using SQL authentication failed.

Server is configured for Integrated authentication only.
```

Explanation:

- The SQL Server instance is configured for Windows Authentication only.
- SQL Server Authentication is not enabled.
- SQL-authenticated connections will fail.

---

# SECTION 5: Server Roles, Database Roles and Object-Level Permissions

## 5.1 Server Roles

Server roles control permissions at the SQL Server instance level.

Training points:

- DBAs or an approved DBA group may require `sysadmin`.
- Non-DBA accounts should not receive unnecessary server-level roles.
- Grant only the permissions required for the assigned responsibilities.

## 5.2 Database Roles

Database roles control permissions inside individual databases.

Examples:

| Database Role | Purpose |
|---|---|
| db_datareader | Read data from user tables and views |
| db_datawriter | Insert, update and delete data |
| db_ddladmin | Perform supported DDL operations |
| db_owner | Full database-level control |
| db_securityadmin | Manage database permissions and role membership |

Training points:

- Non-DBA users should receive appropriate database-level permissions.
- Assign users to database roles according to application requirements.
- Avoid unnecessary `db_owner` membership.

## 5.3 Object-Level Permissions

Object-level permissions are assigned to individual database objects.

Examples:

- Tables
- Views
- Stored Procedures
- Functions

Example:

```sql
GRANT SELECT
ON OBJECT::HumanResources.Employee
TO JohnDev;
```

This grants SELECT permission on the specified object.

## 5.4 Security Review Checklist

1. Windows permissions.
2. SQL Server CONNECT permissions.
3. Server roles.
4. Database roles.
5. Object-level permissions.
6. Verify that non-DBA accounts do not have unnecessary server roles.
7. Identify users without appropriate database roles.
8. Review database permissions periodically.

---

# SECTION 6: SQL Server Administrative Tasks

Important recurring DBA activities:

1. Database Backup.
2. Database Restore.
3. Identify Orphan Users.
4. Fix Orphan Users.
5. Database Refresh.
6. Permission Extraction.
7. Permission Reapplication.
8. Administrative Task Automation.
9. High Availability and Disaster Recovery (HA & DR).

---

# SECTION 7: SQL Server Database Architecture

## 7.1 Database Files

Example Database:

```text
SonyDB
```

Database files:

| File | Description |
|---|---|
| Sonydb.mdf | Primary Data File |
| Sonydb_log.ldf | Transaction Log File |
| Sonydb_DF1.ndf | Secondary Data File |

Important points:

- MDF is the primary data file.
- NDF is a secondary data file.
- LDF is a transaction log file.
- A database can contain multiple data files and transaction log files.

## 7.2 Recommended Storage Separation

Example storage architecture:

| Drive | Capacity | Purpose |
|---|---:|---|
| C:\ | 100 GB | Operating System |
| D:\ | 50 GB | System Databases, SQL Server Software and Patch Files |
| E:\ | 500 GB | SQL Server Data Files |
| L:\ | 300 GB | SQL Server Log Files |
| H:\ | 500 GB | SQL Server Backups |
| T:\ | 150 GB | SQL Server TempDB Files |
| X:\ | 400 GB | Standby / Reserved Storage |

**Total: 2 TB**

Additional points:

- Separate data and log files where possible.
- Separate backup storage from database data storage.
- Monitor disk capacity and free space.
- Plan storage according to database growth.
- Do not treat the example drive sizes as universal sizing recommendations.

## 7.3 Database Components

A SQL Server database contains:

1. Data Files.
2. Transaction Log Files.
3. Database Objects.
4. Database Users.
5. Database Roles.
6. Database Permissions.

Database objects include:

- Tables
- Views
- Stored Procedures
- Functions
- Schemas

---

# SECTION 8: Recovery Models

SQL Server supports three recovery models.

## 8.1 Simple Recovery Model

- Does not support transaction log backups.
- Transaction log space can be reused after transactions are checkpointed.
- Point-in-time recovery is not supported through transaction log backups.

## 8.2 Full Recovery Model

- Supports transaction log backups.
- Supports point-in-time recovery when the required backup chain is available.
- Requires regular transaction log backups.

## 8.3 Bulk-Logged Recovery Model

- Supports transaction log backups.
- Minimally logged operations can reduce logging overhead under qualifying conditions.
- Point-in-time recovery has restrictions when minimally logged operations are present in a log backup.

---

# SECTION 9: SQL Server Backup Types

## 9.1 Standard Backup Types

1. Full Backup.
2. Differential Backup.
3. Transaction Log Backup.

## 9.2 Additional Backup Options

1. Copy-Only Backup.
2. Striped Backup.
3. Mirrored Backup.
4. Filegroup Backup.

### Full Backup

- Backs up the database's allocated data pages and required transaction log records.
- Provides a base for database restoration.

### Differential Backup

- Backs up changes made since the most recent conventional full backup.

### Transaction Log Backup

- Backs up transaction log records.
- Used for transaction log restoration and point-in-time recovery.

### Copy-Only Backup

- Creates an independent backup without changing the normal differential backup base.
- Useful for ad hoc backups.

### Striped Backup

- Splits a backup across multiple backup files.

### Mirrored Backup

- Writes the same backup to multiple destinations.

### Filegroup Backup

- Backs up selected database filegroups.

---

# SECTION 10: SQL Server Restore Types

## 10.1 WITH NORECOVERY

- Leaves the database in a restoring state.
- Allows additional backups to be restored.
- Used when restoring a backup sequence.

## 10.2 WITH RECOVERY

- Completes the restore sequence.
- Makes the database available for normal use.
- No further backups can be applied to that restore sequence.

## 10.3 WITH STANDBY

- Leaves the database in a read-only standby state.
- Allows additional transaction log backups to be restored later.

---

# SECTION 11: SQL Server Logins, Database Users and SIDs

## 11.1 Login vs Database User

A Login is a server-level security principal.

A Database User is a database-level security principal.

Relationship:

```text
SQL Server Instance
    |
    |-- Login
          |
          |-- Database User
                |
                |-- Database Roles
                |
                |-- Object-Level Permissions
```

## 11.2 SID – Security Identifier

SID stands for Security Identifier.

- Every SQL Server login has a SID.
- A database user mapped to a login has a corresponding SID.
- SQL Server uses the SID to associate a database user with its server login.

## 11.3 Source and Destination Example

Source Server:

```text
SL1
SL2
```

Destination Server:

```text
DL1
DL2
```

Source Login SIDs:

| Login | SID |
|---|---|
| SL1 | 0x6FCAE1CDDE84FA42880F85BF4D4AF9D5 |
| SL2 | 0x08E1B7660788EF4EBE5440B9C6219D70 |

Destination Login SIDs:

| Login | SID |
|---|---|
| DL1 | 0xF36906517A60E245968E9C3CF78C6A7D |
| DL2 | 0xCA480E58ABC4E641872430951A9E42D7 |

Database:

```text
Advworks
```

Source database users:

- SL1
- SL2

Destination database users after restoring the source database:

- SL1
- SL2

The restored database users retain their original SIDs.

The destination server contains different login names and SIDs.

This can cause orphaned database users.

---

# SECTION 12: Database Refresh – Production to Test

## 12.1 Scenario

**Task:** Refresh a database from the Production SQL Server to the Test SQL Server.

Source:

```text
Server: Hyderabad
Database: Advworks
Instance: Default
```

Destination:

```text
Server: Hyderabad\Chennai
Database: Advworks
Instance: Named
```

Database details:

| Parameter | Value |
|---|---|
| Source Database | Advworks |
| Database Size | 272 MB |
| Database Files | 2 |
| Destination Database | Advworks |

## 12.2 Database Refresh Approaches

Two approaches:

**Case 1: Avoid orphan users at the beginning**

- Ensure destination logins have matching SIDs before restoring the database.

**Case 2: Fix orphan users after refresh**

- Restore the source database.
- Identify orphaned database users.
- Map the restored users to destination logins.
- Reapply destination-specific permissions.

---

# SECTION 13: Source Database Backup

## 13.1 Pre-Backup Checks

At the source server:

1. Check whether a recent full backup is available.
2. Verify the backup status.
3. Take an ad hoc full backup using COPY_ONLY if required.
4. Verify the backup file location and accessibility.

## 13.2 Source Backup Script

```sql
BACKUP DATABASE [Advworks]
TO DISK = '.\ADVWORKS_SOURCE_4DEC2026_0941PM.BAK'
WITH
    COMPRESSION,
    STATS = 10,
    COPY_ONLY;
```

Important options:

- COMPRESSION – Compresses the backup.
- STATS = 10 – Reports backup progress at 10% intervals.
- COPY_ONLY – Creates a copy-only full backup.

---

# SECTION 14: Destination Database Preparation

Before restoring the source database:

1. Connect to the destination SQL Server.
2. Check the destination database size.
3. Take a destination full backup for safety, if required.
4. Obtain confirmation from the Development Team regarding the backup requirement.
5. Extract existing destination database permissions.

Extract the following:

- Database Users.
- Database Roles.
- Database Role Memberships.
- Database-Level Permissions.
- Schema-Level Permissions.
- Object-Level Permissions.

## 14.1 Check Destination Database Size

```sql
EXEC sp_helpdb 'Advworks';
```

## 14.2 Destination Pre-Refresh Backup

```sql
BACKUP DATABASE [Advworks]
TO DISK =
'.\ADVWORKS_Destination_Before_DBRefresh_4DEC2026_0951PM.BAK'
WITH
    COMPRESSION,
    STATS = 10,
    COPY_ONLY;
```

---

# SECTION 15: Extract Destination Database Permissions

The following script generates permission-related T-SQL statements.

Execute it against the destination database before performing the refresh.

```sql
USE [Advworks];
GO

SET NOCOUNT ON;

-- 1. Create Database Users
SELECT
    'CREATE USER ' + QUOTENAME(dp.name) +
    CASE
        WHEN dp.type IN ('S', 'U', 'G')
             AND sp.name IS NOT NULL
        THEN ' FOR LOGIN ' + QUOTENAME(sp.name)
        ELSE ' WITHOUT LOGIN'
    END +
    CASE
        WHEN dp.default_schema_name IS NOT NULL
        THEN ' WITH DEFAULT_SCHEMA = '
             + QUOTENAME(dp.default_schema_name)
        ELSE ''
    END + ';' AS [Permission Script]
FROM sys.database_principals dp
LEFT JOIN sys.server_principals sp
    ON dp.sid = sp.sid
WHERE dp.principal_id > 4
  AND dp.type IN ('S', 'U', 'G')
  AND dp.name NOT LIKE '##%';

-- 2. Create Custom Database Roles
SELECT
    'CREATE ROLE ' + QUOTENAME(name)
    + ' AUTHORIZATION '
    + QUOTENAME(USER_NAME(owning_principal_id))
    + ';'
FROM sys.database_principals
WHERE type = 'R'
  AND is_fixed_role = 0
  AND principal_id > 0;

-- 3. Add Database Role Memberships
SELECT
    'ALTER ROLE '
    + QUOTENAME(USER_NAME(rm.role_principal_id))
    + ' ADD MEMBER '
    + QUOTENAME(USER_NAME(rm.member_principal_id))
    + ';'
FROM sys.database_role_members rm
WHERE rm.member_principal_id > 4;

-- 4. Database-Level Permissions
SELECT
    CASE
        WHEN perm.state = 'W' THEN 'GRANT'
        ELSE perm.state_desc
    END
    + ' ' + perm.permission_name
    + ' TO '
    + QUOTENAME(USER_NAME(perm.grantee_principal_id))
    + CASE
        WHEN perm.state = 'W'
        THEN ' WITH GRANT OPTION'
        ELSE ''
      END + ';'
FROM sys.database_permissions perm
WHERE perm.class = 0
  AND perm.grantee_principal_id > 4;

-- 5. Schema-Level Permissions
SELECT
    CASE
        WHEN perm.state = 'W' THEN 'GRANT'
        ELSE perm.state_desc
    END
    + ' ' + perm.permission_name
    + ' ON SCHEMA::'
    + QUOTENAME(SCHEMA_NAME(perm.major_id))
    + ' TO '
    + QUOTENAME(USER_NAME(perm.grantee_principal_id))
    + CASE
        WHEN perm.state = 'W'
        THEN ' WITH GRANT OPTION'
        ELSE ''
      END + ';'
FROM sys.database_permissions perm
WHERE perm.class = 3
  AND perm.grantee_principal_id > 4;

-- 6. Object-Level and Column-Level Permissions
SELECT
    CASE
        WHEN perm.state = 'W' THEN 'GRANT'
        ELSE perm.state_desc
    END
    + ' ' + perm.permission_name
    + CASE
        WHEN perm.minor_id > 0
        THEN ' (' + QUOTENAME(COL_NAME(
            perm.major_id, perm.minor_id
        )) + ')'
        ELSE ''
      END
    + ' ON OBJECT::'
    + QUOTENAME(OBJECT_SCHEMA_NAME(perm.major_id))
    + '.'
    + QUOTENAME(OBJECT_NAME(perm.major_id))
    + ' TO '
    + QUOTENAME(USER_NAME(perm.grantee_principal_id))
    + CASE
        WHEN perm.state = 'W'
        THEN ' WITH GRANT OPTION'
        ELSE ''
      END + ';'
FROM sys.database_permissions perm
WHERE perm.class = 1
  AND perm.grantee_principal_id > 4
  AND OBJECT_NAME(perm.major_id) IS NOT NULL;
```

**Execution procedure:**

1. Execute the script in SSMS.
2. Collect the generated SQL statements from each result set.
3. Save the statements separately.
4. Preserve the scripts before refreshing the database.
5. Review and execute the applicable scripts after restoration.

---

# SECTION 16: Restore Source Database at Destination

## 16.1 Restore Preparation

- Connect to the destination instance: `Hyderabad\Chennai`.
- Confirm the source backup is accessible.
- Verify the logical data and log file names.
- Identify the destination data and log file paths.
- Prepare the database for replacement.

## 16.2 Restore Script

```sql
USE [master];
GO

ALTER DATABASE [Advworks]
SET SINGLE_USER
WITH ROLLBACK IMMEDIATE;
GO

RESTORE DATABASE [Advworks]
FROM DISK =
N'L:\MSSQL\SQLBkpsCHENNAI\ADVWORKS_SOURCE_4DEC2026_0941PM.BAK'
WITH
    FILE = 1,
    REPLACE,
    MOVE N'AdventureWorks2019'
        TO N'E:\MSSQL\SQLDATACHENNAI\AdventureWorks2019.mdf',
    MOVE N'AdventureWorks2019_log'
        TO N'H:\MSSQL\SQLLOGSCHENNAI\AdventureWorks2019_log.ldf',
    STATS = 5;
GO
```

## 16.3 Restore Normal Multi-User Access

After a successful restore:

```sql
ALTER DATABASE [Advworks]
SET MULTI_USER;
GO
```

---

# SECTION 17: Identify Orphaned Database Users

## 17.1 What Is an Orphan User?

An orphaned database user is a database user that cannot be correctly mapped to an appropriate login on the SQL Server instance.

Common scenario:

- Database is backed up on the source server.
- Database is restored on the destination server.
- Destination logins have different SIDs.
- Restored database users retain their original SIDs.
- Login and database user SID mappings do not match.

## 17.2 Identify Orphan Users

Original training command:

```sql
USE [Advworks];
GO

EXEC sp_change_users_login 'report';
```

Example output:

| User Name | User SID |
|---|---|
| JohnDev | 0xF5FA2E430B7AD1418CD04E54816FAB3C |
| SL1 | 0x6FCAE1CDDE84FA42880F85BF4D4AF9D5 |
| SL2 | 0x08E1B7660788EF4EBE5440B9C6219D70 |

---

# SECTION 18: Fix Orphaned Database Users

## 18.1 SID Mismatch Example

Destination login:

```text
DL1
```

Before correction:

| Principal | SID |
|---|---|
| DL1 Login SID | 0xF36906517A60E245968E9C3CF78C6A7D |
| DL1 Database User SID | 0x6FCAE1CDDE84FA42880F85BF4D4AF9D5 |

The login SID and database user SID do not match.

## 18.2 Original Training Command – Auto Fix

```sql
USE [Advworks];
GO

EXEC sp_change_users_login
    'auto_fix',
    'DL1';
```

## 18.3 Original Training Command – Update One

```sql
EXEC sp_change_users_login
    'update_one',
    'login_name',
    'user_name';
```

## 18.4 After Correction

| Principal | SID |
|---|---|
| DL1 Login SID | 0xF36906517A60E245968E9C3CF78C6A7D |
| DL1 Database User SID | 0xF36906517A60E245968E9C3CF78C6A7D |

The login and database user now have matching SIDs.

---

# SECTION 19: Reapply Destination Database Permissions

After restoring the source database and fixing the user mappings:

1. Recreate the required destination-specific database users.
2. Recreate custom database roles.
3. Add users to the required database roles.
4. Reapply database-level permissions.
5. Reapply schema-level permissions.
6. Reapply object-level permissions.
7. Validate user access.

## 19.1 Create Database Users

Example generated statements:

```sql
-- CREATE USER [JohnDev]
-- WITHOUT LOGIN
-- WITH DEFAULT_SCHEMA = [dbo];

CREATE USER [DL1]
FOR LOGIN [DL1]
WITH DEFAULT_SCHEMA = [dbo];

CREATE USER [DL2]
FOR LOGIN [DL2]
WITH DEFAULT_SCHEMA = [dbo];
```

## 19.2 Assign Database Roles

```sql
ALTER ROLE [db_datareader]
ADD MEMBER [DL1];

ALTER ROLE [db_datareader]
ADD MEMBER [DL2];
```

## 19.3 Grant Database-Level Permissions

```sql
GRANT CONNECT TO [JohnDev];

GRANT CONNECT TO [DL1];

GRANT CONNECT TO [DL2];
```

## 19.4 Grant Object-Level Permissions

Example:

```sql
GRANT SELECT
ON OBJECT::[HumanResources].[Shift]
TO [JohnDev];

GRANT SELECT
ON OBJECT::[HumanResources].[Department]
TO [JohnDev];

GRANT SELECT
ON OBJECT::[HumanResources].[Employee]
TO [JohnDev];

GRANT SELECT
ON OBJECT::[HumanResources].[EmployeeDepartmentHistory]
TO [JohnDev];

GRANT SELECT
ON OBJECT::[HumanResources].[EmployeePayHistory]
TO [JohnDev];

GRANT SELECT
ON OBJECT::[HumanResources].[JobCandidate]
TO [JohnDev];
```

---

# SECTION 20: Complete Database Refresh Checklist

## Before Database Refresh

1. Confirm source and destination SQL Server instances.
2. Confirm source and destination database names.
3. Check source database size.
4. Check source database file count.
5. Check the latest available full backup.
6. Take an ad hoc COPY_ONLY full backup if required.
7. Verify the backup file.
8. Connect to the destination server.
9. Check destination database size.
10. Take a destination backup if required.
11. Extract destination database users.
12. Extract custom database roles.
13. Extract database role memberships.
14. Extract database-level permissions.
15. Extract schema-level permissions.
16. Extract object-level permissions.
17. Obtain the required application-team approvals.

## During Database Refresh

1. Prepare the destination database.
2. Set the database to SINGLE_USER when necessary.
3. Restore the source full backup.
4. Use REPLACE when authorized and appropriate.
5. Use MOVE to configure destination file locations.
6. Monitor restore progress.
7. Complete the restore with RECOVERY.
8. Return the database to MULTI_USER.

## After Database Refresh

1. Verify database status.
2. Verify database file locations.
3. Check database size.
4. Identify orphaned users.
5. Fix user-to-login mappings.
6. Recreate destination-specific users if required.
7. Reapply database roles.
8. Reapply database permissions.
9. Reapply schema permissions.
10. Reapply object-level permissions.
11. Validate application connectivity.
12. Validate DBA connectivity.
13. Confirm application functionality with the Development Team.
14. Take a post-refresh backup according to the backup policy.

---

# SECTION 21: Additional Learning Points

## 21.1 Important Concepts to Understand

- Windows Login vs SQL Login.
- Windows Group vs SQL Server Group Login.
- SQL Server Login vs Database User.
- SID and SID mismatch.
- Orphaned Database Users.
- Fixed Server Roles vs Custom Server Roles.
- Fixed Database Roles vs Custom Database Roles.
- Database-Level vs Object-Level Permissions.
- Full Backup vs Differential Backup.
- Copy-Only Backup vs Normal Full Backup.
- NORECOVERY vs RECOVERY vs STANDBY.
- Source-to-Destination Database Refresh.
- Database User and Permission Migration.

## 21.2 Practical Training Exercises

1. Create a Windows security group for SQL DBAs.
2. Add multiple Windows users to the group.
3. Create a SQL Server Login for the Windows group.
4. Verify group membership using `xp_logininfo`.
5. Assign the DBA group appropriate server permissions.
6. Create a database user for a Windows login.
7. Assign database roles.
8. Grant object-level SELECT permissions.
9. Take a COPY_ONLY full backup.
10. Restore the database to another SQL Server instance.
11. Identify orphaned database users.
12. Compare login SIDs and database user SIDs.
13. Fix orphaned users.
14. Extract and reapply database permissions.
15. Perform a complete Production-to-Test database refresh.

---

# END OF TRAINING NOTES

**Primary Training Focus:** Windows Administration, SQL Server Security, Database Backup and Restore, SID Mapping, Orphaned User Resolution, and Production-to-Test Database Refresh.
