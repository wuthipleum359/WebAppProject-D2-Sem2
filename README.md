# Event Management Web Application (ASP.NET Core MVC)

A full-stack web application for creating, discovering, and managing campus and community events. Built with **C# ASP.NET Core MVC (.NET 10)**, **Entity Framework Core**, and **Microsoft SQL Server (LocalDB)**.

## Key Features

* **Authentication & Privacy Controls:** Session-based registration and login with profile privacy toggles.
* **Event & Waiting List Management:** Create, edit, delete, and manage events with capacity validation and dynamic waiting-list handling (`Confirmed`, `Waiting`, `Cancelled`, `Remove`).
* **Automated Background Service:** `EventCleanupService` checks event schedules periodically and closes registrations `2 minutes` before the event start time.
* **Live Status & Notification Polling:** Asynchronous updates via JavaScript `Fetch API` poll event lock status and unread notifications without reloading the page.
* **In-App Notifications & Peer Reviews:** `NotificationService` alerts users on joins, cancellations, updates, promotions, and reviews; includes post-event star ratings.
* **Cloud Image Upload:** Supports uploading event covers and profile avatars via the ImgBB REST API.

## Screenshots

### Homepage & Recommended Events
![Homepage and Recommended Events](docs/home-events.jpeg)

### My Events (`Event/Myevent`)
![My Events](docs/my-events.jpeg)

### Manage Participants & Waiting List (`Event/Manage`)
![Manage Event](docs/manage-event.jpeg)

### Create Event Form & Preview (`Event/Create`)
![Create Event](docs/create-event.jpeg)

## My Role & Contributions

* **Event Module (`Controllers/EventController.cs`):** Built the core backend logic for the event lifecycle (create, edit, delete, join/cancel), capacity and waiting-list management, and status updates.
* **Event Views (`Views/Event/`):** Set up the initial Razor view structure and forms for `Create`, `Edit`, `Manage`, `Myevent`, and `Participants` (final UI styling and polish were refined collaboratively with a teammate).

## Tech Stack

* **Backend:** C#, ASP.NET Core MVC (`net10.0`), Entity Framework Core `10.0.3`
* **Database:** Microsoft SQL Server (LocalDB)
* **Frontend:** Razor Views (`.cshtml`), HTML5, Custom CSS, JavaScript (`Fetch API`), jQuery

## Getting Started

1. Clone this repository and open `WebApplicationProject.csproj` in **Visual Studio** (or run from the **.NET 10 SDK** CLI).
2. *(Optional)* Configure your SQL Server connection string in `appsettings.json` (defaults to LocalDB `MyEventAppDB`).
3. *(Optional for image uploads)* Replace `"IMGBB_API_KEY"` with your ImgBB API key in `Controllers/EventController.cs` and `Controllers/ProfileController.cs`.
4. Generate the initial EF Core migration and create the database:
   * **Visual Studio Package Manager Console:**

     ```powershell
     Add-Migration InitialCreate
     Update-Database
     ```
   * **Or .NET CLI:**

     ```bash
     dotnet ef migrations add InitialCreate
     dotnet ef database update
     ```
5. Run the application (`F5` in Visual Studio or `dotnet run`).
6. *(Optional)* Load sample data once by visiting **`GET /Home/SeedMockData`** in your browser.
   * Sample accounts from `Data/MockDB.cs` (all passwords: `123`): `kong@test.com`, `pun@test.com`, `somchai@test.com`, `nancy@test.com`.

## Repository Structure

* `docs/` — UI screenshots displayed in this README
* `Controllers/` — `AccountController`, `EventController`, `HomeController`, `NotificationController`, `ProfileController`, `ReviewController`
* `Models/` — Domain models & view models (`User`, `Event`, `EventParticipation`, `Notification`, `Review`, etc.)
* `Data/` — `ApplicationDbContext` and `MockDB`
* `Services/` — `EventCleanupService` and `NotificationService`
* `Views/` — Razor views (`Account`, `Event`, `Home`, `Notification`, `Profile`, `Review`, `Shared`)
* `wwwroot/` — Custom CSS/JS assets and jQuery libraries

## Known Limitations

Built as a Year 2 coursework prototype for local demonstration, not production deployment:

* Passwords are stored in plaintext and custom session auth is used without ASP.NET Core Identity or `[ValidateAntiForgeryToken]`.
* `HomeController` exposes unauthenticated `[HttpGet]` helper endpoints (`SeedMockData`, `ClearDatabase`) strictly for local testing.
* Several actions lack full ownership/session verification, and `wwwroot/js/showPreview.js` writes form values via `innerHTML`.
* External logo and fallback images rely on third-party image hosts.

---

*Note: Developed as a collaborative team project for a Year 2 Semester 2 web development course at King Mongkut's Institute of Technology Ladkrabang (KMITL).*
