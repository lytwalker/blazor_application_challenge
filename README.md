# Blazor Application Challenge

This project is my solution to the "Create a Blazor Application" challenge in the seventh module, "[Creating Blazor Applications](https://www.linkedin.com/learning/learning-asp-dot-net-core-mvc-razor-pages-web-apis-other-foundations/challenge-create-a-blazor-application?autoplay=true&resume=false)", of the LinkedIn Learning course "[Learning ASP.NET Core: MVC, Razor Pages, Web APIs & Other Foundations](https://www.linkedin.com/learning/learning-asp-dot-net-core-mvc-razor-pages-web-apis-other-foundations)".

## Project Description

This is a basic Blazor Server application created as part of the course. It demonstrates the fundamental concepts of Blazor, including:

*   **Components:** The application is built using reusable Blazor components.
*   **Routing:** The application uses the Blazor router to navigate between pages.
*   **Data Binding:** The Counter page demonstrates data binding and event handling.
*   **Data Fetching:** The Weather page shows how to fetch data from a service and display it.

The application has three main pages:

*   **Home:** The landing page of the application.
*   **Counter:** A simple page with a button that increments a counter.
*   **Weather:** A page that displays a table of weather forecast data.

## How it Works

This is a Blazor Server application. The UI is rendered on the server, and UI updates are sent to the client over a SignalR connection. The application is built on .NET 8.

The main components are:

*   `Program.cs`: Configures the services and the application's request pipeline.
*   `Components/App.razor`: The root component of the application.
*   `Components/Routes.razor`: Defines the application's routes.
*   `Components/Layout/MainLayout.razor`: Defines the main layout of the application, including the navigation menu.
*   `Components/Pages/`: Contains the application's pages (Home, Counter, Weather).

## How to Run

1.  Clone the repository.
2.  Open the solution in Visual Studio or your preferred code editor.
3.  Run the application using `dotnet run` from the project's root directory.4.  
4.  Update "localhost" to "0.0.0.0" in launchSettings.json so that I can access the page in the browser using my local network server's device name instead of "localhost" if I want to.
5.  Open a web browser and navigate to the URL provided in the console (e.g., `https://0.0.0.0:7205` or `http://0.0.0.0:5265`). You can access the application from another device on the same network using the machine's local IP address and the port number.
