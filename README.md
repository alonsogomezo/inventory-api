# Inventory API
This project is an API to manage an inventory database using the technologies: C#, ASP.NET Core, EF Core and PostgreSQL.
## Setup

1. In `psql`, create the database:


```
CREATE DATABASE inventario;
```

2. In the project folder, apply the migration:


```
dotnet ef database update
```

3. Run the API:


```
dotnet run
```

## Endpoints
| Method | Route | Description |
|---|---|---|
| POST | /productos | Creates a product. Returns `400` if the data is invalid. |
| GET | /productos | Returns all the products. Returns `200` with an empty list if the table is empty. |
| DELETE | /productos/{id} | Deletes a product. Returns `204` if deleted, `404` if the id does not exist. |
| PUT | /productos/{id} | Updates a product. Returns `204` if updated, `400` if the data is invalid, and `404` if the id does not exist. |