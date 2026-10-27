# FullStackDotNetShowcase

A portfolio-ready starter demonstrating a full-stack .NET application with ASP.NET Core MVC, REST APIs, Entity Framework Core, SQL Server, responsive UI, Sass/CSS, JavaScript, automated tests, and an Azure DevOps pipeline.

> **Portfolio demo:** This is a sample project for demonstrating code structure and development practices. It is not a production service, and accessibility has not been formally audited or certified. Before claiming WCAG 2.1 AA conformance, complete manual keyboard/screen-reader testing and automated checks with tools such as axe or Accessibility Insights.

## Tech stack

- .NET 8 / ASP.NET Core MVC and Web API
- C# and Entity Framework Core
- SQL Server
- HTML, CSS/Sass, JavaScript
- xUnit tests
- Azure DevOps YAML pipeline

## Repository layout

- `src/FullStackDotNetShowcase.Web` — web application, MVC pages, API endpoints, data layer, and static assets
- `tests/FullStackDotNetShowcase.Tests` — automated tests
- `azure-pipelines.yml` — restore, build, and test pipeline

## Run locally

1. Install the .NET 8 SDK and SQL Server LocalDB (or configure another SQL Server instance).
2. Review `src/FullStackDotNetShowcase.Web/appsettings.json` and update `ConnectionStrings:DefaultConnection` for your environment.
3. From the repository root, run:

   ```bash
   dotnet restore FullStackDotNetShowcase.sln
   dotnet build FullStackDotNetShowcase.sln
   dotnet test FullStackDotNetShowcase.sln
   dotnet run --project src/FullStackDotNetShowcase.Web
   ```

4. Open the local URL printed by ASP.NET Core in the terminal.

## Suggested portfolio enhancements

- Add screenshots and a short demo GIF to this README.
- Add a deployment workflow for Azure App Service.
- Add form validation and error-state screenshots.
- Run accessibility checks and document the findings, including keyboard navigation and screen-reader testing.
- Add a short architecture diagram and API examples.

## Accessibility note

The sample includes semantic HTML and basic responsive styling as a starting point. Do not represent this demo as WCAG 2.1 AA compliant until it has been tested and any findings resolved.

## License

Add a license before making this repository public if you want to specify reuse terms.
