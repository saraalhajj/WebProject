# FullStackAuthProject

A learning project for the assignment requirements:

- React frontend
- ASP.NET Core Web API (.NET 8)
- SQL Server
- Entity Framework Core
- JWT authentication
- Role-based authorization
- Login and Index/Home pages
- Clean Architecture

## Backend

Open `FullStackAuthProject.sln` in Visual Studio 2022/2026.

Make sure .NET 8 SDK is installed.

The default connection string uses LocalDB:

`Server=(localdb)\MSSQLLocalDB;Database=FullStackAuthDb;Trusted_Connection=True;TrustServerCertificate=True;`

In Package Manager Console:

`Update-Database`

Then run the API.

## Frontend

Open a terminal in the `Frontend` folder:

`npm install`

Then:

`npm run dev`

The frontend expects the API at:

`https://localhost:7001/api`

If Visual Studio runs the API on a different HTTPS port, update `Frontend/src/api.js`.

## Authentication

Register a new account from the React Register page.

The default role for new accounts is `User`.

The admin endpoint is protected with:

`[Authorize(Roles = "Admin")]`

For a production application, do not hard-code JWT secrets and add proper admin provisioning.
