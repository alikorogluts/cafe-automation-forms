# Café management for Windows

A C# Windows Forms application for managing users, products and recipes. [Anamenu.cs](Anamenu.cs) connects the main menu to the forms. [Urunler.cs](Urunler.cs) handles products, while [BarRecete.cs](BarRecete.cs) and [MutfakRecete.cs](MutfakRecete.cs) handle bar and kitchen recipes.

## Build

1. On Windows, install Visual Studio with the .NET desktop workload and .NET Framework 4.7.2 targeting pack.
2. Open [No1.sln](No1.sln), restore NuGet packages and build the solution.
3. Review [Baglanti.cs](Baglanti.cs) and point the SQL Server connection at a disposable development database before starting the application.

## Database dependency

The repository does not include a complete database setup script. Compare the SQL statements in the forms with the test schema before signing in. Verify product creation and editing with synthetic records only.
