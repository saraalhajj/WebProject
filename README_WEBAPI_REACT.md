# WebApiReact

This repository contains a simple ASP.NET Core Web API with a minimal React frontend (ClientApp).

Requirements
- .NET 7 SDK (or adjust TargetFramework in WebApiReact.csproj)
- Node.js and npm

Run (development)
1. Start the API backend:

   dotnet run

   The API will start and Swagger UI is available at /swagger when running in Development.

2. Start the React dev server (in a separate terminal):

   cd ClientApp
   npm install
   npm start

   The React dev server will proxy requests to the API when fetching /weatherforecast.

Production build
1. Build the React app:

   cd ClientApp
   npm run build

2. Copy the produced build files from ClientApp/build into the server's wwwroot folder (or configure CI to do that). The server will then serve the static files and fallback to index.html.

Notes
- Adjust ports and settings in Properties/launchSettings.json as needed.
