1. Add a new database in SQL Server Object Explorer: 
![image](https://github.com/AniaPietrusewicz/JAG-Wiki/assets/34953224/8c5f55a1-99db-4135-91d5-1cf778dcf938)
Right click properties on the SQL server and get the ConnectionString. Override the ConnectionString in appsettings.json.

2. From the Package Manager Console: set the Default Project dropdown to JAG.Infrastructure and run the following command:
update-database -Context ApplicationDbContext

