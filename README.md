# Coffee Shop Website

Coffee shop site with an Angular front end and an ASP.NET Core Web API. The public pages are branded **Kahwa**. Visitors can browse products, register, and log in. Product create, edit, and delete are available on the products page. A logged-in user’s `Count` field is incremented when **Add to cart** is used; there is no separate cart or order table.

The API has no authentication. Login loads the user list and compares email and password in the browser.

## Features

**Angular app**

- Landing page with static story, stats, and gallery sections.
- Products page (`/home`) that lists products from the API (name, description, price, image).
- Add, edit, and delete products from the products page.
- Register (`/insert-user`) posts a new user to the API.
- Login is a modal: it requests all users and matches email and password on the client.
- After login, **Add to cart** updates that user’s `Count` and the navbar shows the count.

**API**

- `GET/POST/PUT/DELETE` for `api/Products` and `api/Users`.
- Swagger UI in Development.
- CORS allows `http://localhost:4200`.
- A template `WeatherForecast` endpoint is present and is not used by the Angular app.

## Tech stack

- Angular 13, TypeScript, RxJS, Angular HttpClient
- Bootstrap 5 and Font Awesome (loaded from CDN in `index.html`)
- ASP.NET Core 5 Web API
- Entity Framework Core 5 with SQL Server
- Swashbuckle (Swagger)

## Project structure

```
Coffee-shop-website/
├── README.md
├── Angular/                      # Angular 13 SPA
│   ├── package.json
│   ├── angular.json
│   └── src/app/
│       ├── app.module.ts         # Routes: '', 'home', 'home/:id', 'insert-user'
│       ├── components/           # main, home, nav-bar, footer, login, inser-user
│       ├── models/
│       └── services/             # products.service.ts, users.service.ts
└── Web-API/
    ├── AngularProjectAPI.sln
    └── ProjectAPI/
        ├── AngularProjectAPI.csproj
        ├── Startup.cs
        ├── appsettings.json      # ConnectionStrings:DevConnection
        ├── Controllers/          # Products, Users, WeatherForecast
        ├── Models/               # Product, User, ProductContext
        └── Migrations/
```

`Product` stores `Name`, `Price`, `Description`, and `Image`. `User` stores `Name`, `Email`, `Phone`, `Password`, and `Count`.

## How to run

**Prerequisites**

- [.NET 5 SDK](https://dotnet.microsoft.com/download/dotnet/5.0)
- SQL Server
- Node.js and npm (Angular CLI 13)
- EF Core tools if you apply migrations from the CLI

**Database**

Update `DevConnection` in `Web-API/ProjectAPI/appsettings.json` if needed. The default uses local SQL Server with Windows authentication and database `AngularProductDB`:

```
Server=.;Database=AngularProductDB;Trusted_Connection=True;MultipleActiveResultSets=True;
```

Apply the schema:

```bash
cd Web-API/ProjectAPI
dotnet ef database update
```

There is no seed data. Add products from the UI or through Swagger after the API is running.

**API**

The Angular services call `http://localhost:27969/api`. That port matches the IIS Express profile. The Kestrel profile in `launchSettings.json` uses `http://localhost:5000`; if you run with `dotnet run`, either use a URL that listens on 27969 or change `PathUrl` in the Angular services.

IIS Express (matches the front end as committed):

```bash
cd Web-API/ProjectAPI
dotnet run --launch-profile "IIS Express"
```

Swagger in Development: [http://localhost:27969/swagger](http://localhost:27969/swagger)

**Angular**

```bash
cd Angular
npm install
npm start
```

Open [http://localhost:4200](http://localhost:4200). Keep the API running on port 27969 so product and user requests succeed.
