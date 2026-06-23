# StudentsAppSQL9Pro

A simple ASP.NET Core Razor Pages CRUD application built for learning server-side web development with C# and SQL Server.

This project was developed as part of coursework and focuses on implementing a layered architecture, database connectivity, and common CRUD operations using ASP.NET Core.

---

## Tech Stack

* C#
* .NET 10 (`net10.0`)
* ASP.NET Core Razor Pages
* SQL Server
* Microsoft.Data.SqlClient
* AutoMapper
* Serilog

---

## Features

* Create new students
* View all students
* Update student information
* Delete student records
* Success feedback pages after actions
* Request and file logging
* Layered project architecture

---

## Architecture

The application follows a simple layered architecture:

```text
Pages (UI)
   ↓
Services (Business Logic)
   ↓
DAO (Data Access)
   ↓
SQL Server
```

Project responsibilities:

* **Pages/** → Razor Pages and user interactions
* **Services/** → Business logic layer
* **DAO/** → Database operations
* **DTO/** → Data transfer objects
* **Core/DBHelper.cs** → SQL connection management

---

## Project Structure

```text
StudentsAppSQL9Pro
│
├── Pages/
│   └── Students/
├── Services/
├── DAO/
├── DTO/
├── Core/
│   └── DBHelper.cs
├── Logs/
├── appsettings.json
└── Program.cs
```

---

## Prerequisites

Before running the project, make sure you have installed:

* .NET 10 SDK
* SQL Server

---

## Configuration

Set your connection string using User Secrets.

Initialize:

```bash
dotnet user-secrets init
```

Set connection string:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your_connection_string>"
```

You may also configure it locally through:

```text
appsettings.Development.json
```

---

## Run Locally

Restore dependencies:

```bash
dotnet restore
```

Run the application:

```bash
dotnet run --project StudentsAppSQL9Pro/StudentsAppSQL9Pro.csproj
```

Default development URLs are configured in:

```text
Properties/launchSettings.json
```

---

## Logging

Serilog is configured for:

* Console logging
* File logging

Logs are stored in:

```text
Logs/logs.txt
```

---

## Educational Purpose

This project was created for educational purposes and practice with:

* ASP.NET Core Razor Pages
* SQL Server integration
* Layered architecture
* CRUD application development
* Logging and configuration management
