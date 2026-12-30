# OOP2 Individual Assignment — Role with Session
## Employee Management System (C# Windows Forms + SQL Server)

### Implemented
- Three application roles: `SuperAdmin`, `HRManager`, `Employee`.
- Abstract `AppUser` base class and role-specific subclasses.
- Polymorphic dashboard title and permission methods.
- Static `Session` stores the authenticated user and is cleared on logout.
- Parameterized SQL authentication and PBKDF2-HMAC-SHA256 password hashing with per-user salt.
- Account status check (`Active`, `Pending`, `Suspended`).
- New registrations are always `Employee`; users cannot grant themselves privileged roles.
- Role permissions: SuperAdmin can add/update/delete; HRManager can add/update; Employee has read-only access.
- Employee CRUD, search, department lookup, and logout.

### Setup
1. Open `EmployeeManagementCRUD.sln` in Visual Studio 2022.
2. Execute `Database/schema.sql` using SQL Server Management Studio connected to `(localdb)\MSSQLLocalDB`.
3. Rebuild the solution and press F5.
4. Register three accounts.
5. In SQL Server, assign roles to two test accounts:
   ```sql
   USE dbEmployeeDetails;
   UPDATE dbo.AppUsers SET Role=N'SuperAdmin' WHERE Username=N'admin_username';
   UPDATE dbo.AppUsers SET Role=N'HRManager' WHERE Username=N'hr_username';
   ```
   Replace the sample usernames with the accounts you registered. The remaining account stays Employee.
6. Log in separately with each account to demonstrate the role-specific permissions.
7. Click Logout and verify the session is cleared and the login screen returns.

### Important
- This is an Employee Management domain adaptation using SuperAdmin, HRManager, and Employee roles.
- The project source was updated and packaged, but it has not been compiled or run in Visual Studio in this environment. Please rebuild and test it on your Windows machine before submission.
- The role update SQL is for instructor/demo setup only. Do not allow ordinary users to select SuperAdmin or HRManager during registration.


## Fixing an existing database (Role / Status columns)
If Registration reports `Invalid column name 'Role'` or `Invalid column name 'Status'`, execute `Database/FIX_ROLE_STATUS_COLUMNS.sql` in SSMS against `(localdb)\MSSQLLocalDB` and database `dbEmployeeDetails`. This safely adds the missing columns to the exact `dbo.AppUsers` table queried by `UserRepository.cs`. Then rebuild and restart the application.
