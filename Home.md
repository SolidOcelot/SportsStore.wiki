To open the project you must have the latest versions of .Net Core and Entity Framework Core.
The project uses Entity Framework Core so to run it the database migrations must be applied.
There is already a migrations folder in the project so the database must only be updated. 
The project uses a local database.

To update the database (in this case create them):
1. Open NuGet Package Manager Console (Tools > NuGet Package Manager > Package Manager Console)
2. Run Update-Database -Context ApplicationDbContext.
3. Update-Database -Context AppIdentityDbContext
