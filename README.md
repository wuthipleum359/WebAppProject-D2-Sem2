# Event Management Web Application (ASP.NET Core MVC)

A full-stack web application designed for creating, discovering, and managing campus and community events. Built with C# ASP.NET Core MVC, Entity Framework Core, and Microsoft SQL Server.

## Key Features
- **Authentication & Privacy Controls:** Session-based user registration and login with customizable profile privacy settings (public/private profile, email visibility, and event history display).
- **Event & Waiting List Management:** Create, edit, and manage events with automated participant capacity validation and dynamic waiting-list (`WaitingList`) queue calculation.
- **Automated Background Service:** Implemented `EventCleanupService` (`BackgroundService`) to periodically check event schedules and automatically close registrations prior to start time.
- **Real-Time Status Polling:** Asynchronous front-end updates using JavaScript `Fetch API` to dynamically refresh registration locks and button states without reloading the page.
- **In-App Notifications & Peer Reviews:** Built-in `NotificationService` for real-time activity alerts and a post-event star-rating and review module (supporting anonymous feedback) for hosts and participants.
- **Cloud Image Hosting:** Integrated external image upload functionality via the ImgBB REST API.

## Tech Stack
- **Backend:** C#, ASP.NET Core MVC (.NET), Entity Framework Core
- **Database:** Microsoft SQL Server (LocalDB)
- **Frontend:** Razor Views (`.cshtml`), HTML5, CSS3, JavaScript (ES6 / Fetch API), Bootstrap, jQuery

## Getting Started
1. Clone this repository and open `WebApplicationProject.csproj` in **Visual Studio**.
2. Configure your database connection string in `appsettings.json` and replace `"YOUR_IMGBB_API_KEY"` with your own ImgBB API key in `Controllers/EventController.cs` and `Controllers/ProfileController.cs`.
3. Open **Package Manager Console** (`Tools -> NuGet Package Manager -> Package Manager Console`) and apply migrations:
   ```powershell
   Update-Database
   ```
4. Build and run the application (`F5`).

---
*Note: Developed as a collaborative team project at King Mongkut's Institute of Technology Ladkrabang (KMITL).*
