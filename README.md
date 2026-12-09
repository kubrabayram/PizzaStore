# PizzaStore API

A small REST API for managing pizzas, built with **ASP.NET Core Minimal APIs** and **EF Core (SQLite)**.

## Features
- CRUD endpoints: `GET /pizzas`, `GET /pizza/{id}`, `POST /pizza`, `PUT /pizza/{id}`, `DELETE /pizza/{id}`
- Swagger UI served at the root URL
- EF Core migrations and seed data (Margherita, Pepperoni, Vegetarian)
- CORS enabled, Dockerfile included

## Run
```bash
dotnet run
```
Open `http://localhost:<port>/` to use Swagger UI.

## Tech
C#, .NET, ASP.NET Core Minimal API, Entity Framework Core, SQLite, Swagger, Docker
