# Basics of MVC

## Project Overview

A small ASP.NET Core MVC sample demonstrating the request-to-view flow with a home page and employee examples.
It is intended as a learning project, not a production employee-management system.

## Features and Flow

- The default route opens the home controller.
- `EmployeeController` demonstrates string, array, and in-memory `Employee` model views.
- The application renders Razor views; employee examples are hard-coded and are not persisted.

## Technology Stack

- C# and ASP.NET Core MVC, targeting .NET 6 (`Basics.csproj`).
- Razor views, Bootstrap and the jQuery validation assets included under `wwwroot`.
- No database or external service is configured.

## Repository Structure

- `Controllers/`: home and employee MVC actions.
- `Models/`: `Employee` and error view models.
- `Views/`: Razor pages for the controllers.
- `wwwroot/`: static CSS, JavaScript, and bundled client-side libraries.
- `Program.cs`: service registration, middleware, and default route.

## Setup and Run

Install the .NET 6 SDK, then run from the repository root:

```sh
dotnet restore Basics.csproj
dotnet run --project Basics.csproj
```

Open the local URL printed by `dotnet run`. No environment variables are required by the checked-in code.
No automated test project is present; `dotnet build Basics.csproj` checks compilation.

## Architecture and Integrations

ASP.NET Core registers MVC controllers with views, serves static files, and routes
`{controller=Home}/{action=Index}/{id?}`. The employee examples are created in the controller for display.

## Roadmap and Known Limitations

- Employee records are sample in-memory data; create, update, delete, and persistence features are not present.
- No TODO/FIXME markers or automated test project were found in the source tree.

## Verification Required

The available Git history contains only the initial project snapshot, so prior design intent is not documented.
