# Cafe Management Desktop

A C# Windows Forms application for organizing café inventory, recipes and menu costing. This desktop version complements the separately developed [Cafe Management Web](https://github.com/alikorogluts/cafe-management-web) project.

![C#](https://img.shields.io/badge/C%23-.NET%20Framework-512BD4?logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows%20Forms-4.7.2-0078D4?logo=windows&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-CC2927?logo=microsoftsqlserver&logoColor=white)

## Features

| Module | Purpose |
| --- | --- |
| Main menu | Navigate between business modules |
| Products | Maintain ingredients, stock and costs |
| Kitchen recipes | Define menu ingredients and recipe quantities |
| Bar recipes | Organize drink recipes |
| Prepared recipes | Maintain reusable components |
| Sales volume | Record and review sold products |
| Users | Access and account management |

## Technology and source

- **C# / .NET Framework 4.7.2** — desktop application
- **Windows Forms** — native Windows interface
- **SQL Server** — database operations via SQL connections
- **Visual Studio** — solution and Windows installer project

The original [No1.sln](No1.sln) references the [No1 application](No1/No1.csproj) and an installer project. Its modules include [main menu](No1/Anamenu.cs), [products](No1/Urunler.cs), [bar recipes](No1/BarRecete.cs) and [kitchen recipes](No1/MutfakRecete.cs).

## Run on Windows

1. Install Visual Studio with the **.NET desktop development** workload and the .NET Framework 4.7.2 targeting pack.
2. Open `No1.sln`, restore NuGet packages and build the application project. The installer project may require the Visual Studio Installer Projects extension.
3. Review the [database connection helper](No1/Baglanti.cs) and configure an isolated SQL Server test database before starting the app.
4. Start the Windows Forms application and use synthetic data to exercise the product and recipe forms.

## Project status

This is a historical portfolio project; it is not a production-ready system. The repository does not include a complete reproducible SQL database setup. The original schema and stored procedures are required to test database-dependent operations. Do not use actual café or customer records.

## Related project

[**Cafe Management Web**](https://github.com/alikorogluts/cafe-management-web) — ASP.NET Core MVC / .NET 6 web application for the same business domain.

---

Developed by **Ali Köroğlu**.
