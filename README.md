# Gym Management System

![ASP.NET Core 9](https://img.shields.io/badge/ASP.NET%20Core-9.0-512BD4?logo=dotnet)
![C#](https://img.shields.io/badge/Language-C%23-239120?logo=csharp)
![Entity Framework Core](https://img.shields.io/badge/Entity%20Framework-Core-512BD4)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927?logo=microsoftsqlserver)
![Architecture](https://img.shields.io/badge/Architecture-Layered%20Architecture-success)

A web-based Gym Management System built with **ASP.NET Core 9 MVC, Entity Framework Core, and SQL Server**, designed to manage the daily operations of a gym through a centralized administrative platform.

The system helps gym administrators and staff manage members, subscriptions, payments, training classes, trainers, and attendance while enforcing essential business rules to ensure accurate records and reliable operations.

The project focuses on practical backend development, business logic implementation, database management, authentication, authorization, and maintainable application architecture.

## Table of Contents

- [Key Features](#key-features)
- [Business Logic Highlights](#business-logic-highlights)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Design Decisions](#design-decisions)
- [Screenshots](#screenshots)
- [Getting Started](#getting-started)
- [User Roles](#user-roles)
- [Known Limitations](#known-limitations)
- [What I Learned](#what-i-learned)
- [Author](#author)

## Key Features

### Member Management
- Add, update, search, and paginate gym members.
- Upload and manage member profile photos.
- Prevent duplicate phone numbers.
- View member subscription history.
- Track paid amounts and outstanding balances.

### Subscription Management
- Create and renew subscriptions.
- Freeze and unfreeze subscriptions.
- Cancel subscriptions.
- Enforce one open subscription per member (active or frozen).
- Automatically schedule renewals to start after the current subscription ends.

### Payment Management
- Record initial subscription payments.
- Support additional and installment payments.
- Track total subscription price, paid amount, and remaining balance.
- Prevent payments that exceed the outstanding balance.

### Classes and Booking
- Schedule training classes and assign trainers.
- Define class capacity limits.
- Prevent overlapping classes in a trainer's schedule.
- Allow members to book and cancel classes.
- Reuse existing booking records when a member books again after cancellation.
- Verify subscription validity for the scheduled class date.

### Attendance Management
- Check in members using their phone numbers.
- Require an active subscription for attendance check-in.
- Record attendance check-in and check-out times.

### Dashboard and Reporting
- Total registered members.
- Active subscriptions.
- Subscriptions expiring within the next seven days.
- Today's attendance.
- Upcoming training classes.
- Monthly revenue overview.

## Business Logic Highlights

The project implements several business rules designed to reflect real-world gym operations:

- **Subscription Freezing:** Freezing a subscription extends its expiration date by the number of frozen days, ensuring members do not lose their paid subscription time.
- **Historical Price Preservation:** Each subscription stores its original purchase price, so future changes to membership plan prices do not affect existing subscriptions.
- **Installment Payments:** Members can pay their subscription balance through multiple payments, with overpayment protection.
- **Automatic Renewal Scheduling:** Renewals begin the day after the current subscription expires, preventing overlapping subscription periods.
- **Booking Validation:** Class booking checks class capacity, trainer schedule conflicts, and subscription validity on the class date.
- **Automatic Subscription Expiration:** A background service checks and closes expired subscriptions daily.

## Technology Stack

| Area | Technology |
|---|---|
| Backend Framework | ASP.NET Core 9 MVC |
| Programming Language | C# |
| ORM | Entity Framework Core |
| Database | SQL Server |
| Authentication | ASP.NET Core Identity |
| Authorization | Role-Based Authorization |
| Validation | FluentValidation |
| Object Mapping | AutoMapper |
| Logging | Serilog |
| Frontend | HTML, CSS, JavaScript |
| UI Framework | Bootstrap 5 |
| Icons | Bootstrap Icons |
| Background Processing | Hosted Background Service |

## Architecture

The application follows a **Layered Architecture**, separating presentation, business logic, and data access responsibilities.

### Project Structure

```text
Gym Management System/
│
├── Gym Management System/
│   ├── Controllers/
│   ├── Views/
│   ├── Middleware/
│   └── Application Startup
│
├── GymSystem.BLL/
│   ├── Services/
│   ├── ViewModels/
│   ├── Validators/
│   └── AutoMapper Profiles
│
├── GymSystem.DAL/
│   ├── Entities/
│   ├── Data/
│   ├── Configurations/
│   ├── Repositories/
│   ├── UnitOfWork/
│   └── Migrations/
│
├── docs/
│   └── Screenshots/
│
└── Gym Management System.sln
```

### Responsibilities

- **Presentation Layer:** Handles HTTP requests, MVC controllers, views, middleware, and user interaction.
- **Business Logic Layer (BLL):** Contains application services, business rules, ViewModels, validation, and object mapping.
- **Data Access Layer (DAL):** Handles database entities, Entity Framework Core, database configurations, repositories, and Unit of Work.

### Request Processing Flow

```text
HTTP Request
     |
     v
Controller
     |
     v
FluentValidation
     |
     v
Business Service (BLL)
     |
     v
Unit of Work / Repository
     |
     v
Entity Framework Core
     |
     v
SQL Server
```

## Design Decisions

### Repository and Unit of Work Patterns
Separate business operations from database access and coordinate persistence operations through a centralized Unit of Work.

### Input Validation and Business Rules
Validation is handled at two levels:

- **FluentValidation:** Validates incoming data and input requirements.
- **Business Services:** Enforce application-specific rules and throw typed exceptions when business operations are invalid.

### Soft Delete
Implements soft deletion using Entity Framework Core global query filters.

Deleted records remain in the database to preserve historical information, such as subscriptions and payments.

Filtered unique indexes allow previously used phone numbers to be reused after a member is deleted.

### Audit Fields
Automatically manages audit information, including creation, update, and deletion timestamps and user information through customized `SaveChanges` operations.

### Global Exception Handling
Centralized exception middleware handles application errors:

- `NotFoundException` for missing resources.
- `BusinessRuleException` for invalid business operations.
- Unexpected exceptions are logged using Serilog.

### Background Processing
A hosted background service automatically checks for overdue subscriptions and updates their expiration status daily.

## Screenshots

The following screenshots illustrate the main application screens.

### Dashboard

![Dashboard](docs/dashboard.png)

### Member Management and Subscriptions

| Members | Subscription Details |
|---|---|
| ![Members](docs/members.png) | ![Subscription](docs/subscription.png) |

### Classes and Attendance

| Classes | Attendance |
|---|---|
| ![Classes](docs/classes.png) | ![Attendance](docs/attendance.png) |

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- .NET 9 SDK.
- SQL Server, SQL Server Express, or LocalDB.
- Visual Studio 2022 or another compatible IDE.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Karem-Elghaly/Gym-Management-System.git
cd Gym-Management-System
```

**2. Configure the application**

Locate the `Gym Management System` web project.

Copy:

```text
appsettings.Development.example.json
```

to:

```text
appsettings.Development.json
```

Configure your own database connection and administrator credentials.

**3. Database Configuration**

If you are not using LocalDB, update the following configuration:

```text
ConnectionStrings:DefaultConnection
```

Use your own SQL Server connection details.

**4. Run the Application**

Open the solution in Visual Studio or run the project using the .NET CLI.

The application initializes the database, applies migrations, and seeds the default membership plans and administrator account during startup.

**5. Sign In**

Use the administrator credentials configured in your development settings.

### Development Demo Data

When `SeedDevData` is enabled in the Development environment, the application generates sample data, including:

- Members.
- Subscriptions.
- Payments.
- Training classes.
- Attendance records.

This allows developers to explore the application's functionality without manually entering all the data.

## User Roles

The system supports role-based access control with three main roles:

| Role | Responsibilities |
|---|---|
| Admin | Full system access, including record deletion, subscription cancellation, and user management. |
| Receptionist | Manage members, subscriptions, payments, attendance, classes, trainers, and membership plans without deletion permissions. |
| Trainer | View assigned training classes. |

**Note:** Trainer dashboard access and redirection should be verified against the implemented authorization and dashboard routing behavior.

## Known Limitations

The following limitations are currently identified:

- **Concurrent Operations:** Simultaneous requests may both pass checks for one open subscription per member or the last available class seat. Serializable transactions or appropriate database-level constraints are needed to eliminate these race conditions.
- **UTC Date Boundaries:** Timestamps are stored in UTC, so attendance day boundaries currently follow UTC rather than the gym's local timezone.
- **Automated Testing:** Automated unit and integration tests have not yet been implemented.

## What I Learned

Working on this project strengthened my practical understanding of:

- Designing layered ASP.NET Core applications.
- Separating validation, business rules, and data access responsibilities.
- Implementing Repository and Unit of Work patterns.
- Managing subscription lifecycles and installment-based payments.
- Handling soft deletion, filtered unique indexes, and historical data preservation.
- Implementing role-based authorization and centralized exception handling.
- Building background services for scheduled business operations.
- Translating real-world gym requirements into maintainable backend logic.

## Author

**Karem Elghaly**  
.NET Backend Developer

- [GitHub](https://github.com/Karem-Elghaly)
- [LinkedIn](https://www.linkedin.com/in/karem-elghaly-a7b3a2396)
- Email: karemelghaly27@gmail.com

---

*Developed using C#, ASP.NET Core 9, Entity Framework Core, and SQL Server.*
