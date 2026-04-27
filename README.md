# 🎉 EventManagementCore

A full-featured **ASP.NET Core MVC** web application for managing clients and their event registrations, built with Entity Framework Core, ASP.NET Identity, and a clean layered architecture.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Data Models](#data-models)
- [Controllers](#controllers)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Usage](#usage)
- [Role & Authorization](#role--authorization)
- [Screenshots](#screenshots)
- [Contributing](#contributing)

---

## Overview

**EventManagementCore** is a web-based event management system that allows administrators to:

- Manage **clients** (create, edit, delete with profile image upload)
- Manage **events** (CRUD operations)
- Assign multiple events to a single client via a junction table (`EventService`)
- Control access through **role-based authorization** using ASP.NET Identity

---

## ✨ Features

- ✅ Client management with profile image upload
- ✅ Multi-event assignment per client (many-to-many relationship)
- ✅ Dynamic event addition via AJAX partial views
- ✅ Role-based access control (Admin, Manager roles)
- ✅ User & role management panel
- ✅ Marital status and date of birth tracking
- ✅ Responsive layout via shared `_Layout.cshtml`
- ✅ Success/error partial view feedback on form submissions

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Framework | ASP.NET Core MVC (.NET 6/7/8) |
| ORM | Entity Framework Core |
| Auth | ASP.NET Core Identity |
| Database | SQL Server |
| Frontend | Razor Views (CSHTML), Bootstrap |
| File Storage | Local file system (wwwroot/Images) |

---

## 📁 Project Structure

```
EventManagementCore/
│
├── Controllers/
│   ├── ClientsController.cs       # Client CRUD + image upload + event assignment
│   ├── EventsController.cs        # Event CRUD
│   └── RoleController.cs          # Role creation & user-role assignment
│
├── Models/
│   ├── Client.cs                  # Client entity
│   ├── Event.cs                   # Event entity
│   ├── EventService.cs            # Junction table (Client ↔ Event)
│   └── ViewModels/
│       └── ClientVM.cs            # ViewModel for Client form (includes IFormFile)
│
├── Views/
│   ├── Clients/
│   │   ├── Index.cshtml
│   │   ├── Create.cshtml
│   │   ├── Edit.cshtml
│   │   └── Delete.cshtml
│   ├── Events/
│   │   ├── Index.cshtml
│   │   ├── Create.cshtml
│   │   └── Edit.cshtml
│   ├── Role/
│   │   ├── Index.cshtml
│   │   └── AssignRole.cshtml
│   └── Shared/
│       └── _Layout.cshtml
│
├── Data/
│   └── ApplicationDbContext.cs
│
└── wwwroot/
    └── Images/                    # Uploaded client profile images
```

---

## 🗃 Data Models

### `Client`
| Property | Type | Description |
|---|---|---|
| `ClientId` | `int` | Primary Key |
| `ClientName` | `string` | Required |
| `BirthDate` | `DateTime` | Required, formatted as `date` |
| `Age` | `int` | Client age |
| `Image` | `string` | Path to profile image |
| `MaritalStatus` | `bool` | True = Married |
| `EventServices` | `ICollection<EventService>` | Navigation property |

### `Event`
| Property | Type | Description |
|---|---|---|
| `EventId` | `int` | Primary Key |
| `EventName` | `string?` | Required |
| `EventServices` | `ICollection<EventService>` | Navigation property |

### `EventService` *(Junction Table)*
| Property | Type | Description |
|---|---|---|
| `EventServiceId` | `int` | Primary Key |
| `ClientId` | `int` | FK → Client |
| `EventId` | `int` | FK → Event |

---

## 🎮 Controllers

### `ClientsController`

| Action | Method | Route | Description |
|---|---|---|---|
| `Index` | GET | `/Clients` | Lists all clients with their events |
| `Create` | GET | `/Clients/Create` | Shows create form |
| `Create` | POST | `/Clients/Create` | Creates client with image + events |
| `Edit` | GET | `/Clients/Edit/{id}` | Shows edit form with current data |
| `Edit` | POST | `/Clients/Edit/{id}` | Updates client; replaces old events |
| `Delete` | GET | `/Clients/Delete/{id}` | Shows delete confirmation |
| `Delete` | POST | `/Clients/Delete/{id}` | Deletes client and related events |
| `AddNewEvent` | GET | `/Clients/AddNewEvent` | Returns partial view for event dropdown |

### `EventsController`

Standard CRUD for the `Event` model:
`Index` → `Create` → `Edit` → `Delete` → `Details`

### `RoleController`

| Action | Method | Description |
|---|---|---|
| `Index` | GET/POST | View + create a new role |
| `AssignRole` | GET | View available users & roles |
| `AssignRole` | POST | Assign a role to a user by email |

---

## 🚀 Getting Started

### Prerequisites

- [.NET SDK 6.0+](https://dotnet.microsoft.com/download)
- [SQL Server](https://www.microsoft.com/en-us/sql-server) or SQL Server Express
- Visual Studio 2026 or VS Code

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/SKahasun/Event_Management-AVC_Core
   cd Event_Management-AVC_Core
   ```

2. **Restore dependencies**
   ```bash
   dotnet restore
   ```

3. **Apply database migrations**
   ```bash
   dotnet ef database update
   ```

4. **Run the application**
   ```bash
   dotnet run
   ```

5. Open your browser at `https://localhost:5001`

---

## ⚙️ Configuration

Update your `appsettings.json` with your SQL Server connection string:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=EventManagementCoreDb;Trusted_Connection=True;MultipleActiveResultSets=true"
  }
}
```

Make sure the `wwwroot/Images/` folder exists and is writable for profile image uploads.

---

## 🧑‍💻 Usage

### Adding a Client
1. Navigate to **Clients → Create**
2. Fill in name, date of birth, age, marital status
3. Upload a profile image
4. Select one or more events using the dynamic event picker
5. Submit — a success/error message will be shown via partial view

### Managing Events
1. Navigate to **Events → Create**
2. Enter an event name and save
3. Events will appear in the dropdown during client creation/editing

### Assigning Roles
1. Navigate to **Role → Index** to create roles (e.g., `Admin`, `Manager`)
2. Navigate to **Role → AssignRole** to assign a role to a registered user by email

---

## 🔐 Role & Authorization

The application uses **ASP.NET Core Identity** for authentication and role-based authorization.

| Role | Permissions |
|---|---|
| `Admin` | Full access: Clients, Events, Roles |
| `Manager` | Edit and view clients |
| *(Unauthenticated)* | Restricted (auth guards commented out — enable for production) |

> **Note:** The `[Authorize(Roles = "...")]` attributes are currently commented out in the controllers. Uncomment them before deploying to production.

```csharp
// Uncomment to enforce role-based access:
[Authorize(Roles = "Admin")]
public IActionResult Create() { ... }

[Authorize(Roles = "Admin,Manager")]
public async Task<IActionResult> Edit(int? id) { ... }
```

> Built with ❤️ using ASP.NET Core MVC
