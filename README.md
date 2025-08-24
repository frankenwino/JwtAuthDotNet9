# JWT Authentication in .NET 9

A modern ASP.NET Core API application demonstrating JWT (JSON Web Token) authentication with .NET 9 features.

Follows Patrick God's tutorial [here](https://youtu.be/6EEltKS8AwA)

## Overview

This project implements a secure authentication system using JWT tokens in an ASP.NET Core application. It provides endpoints for user registration, login, and a protected route that requires authentication.

## Features

- User registration with password hashing
- JWT-based authentication
- Token validation and verification
- Protected API endpoints
- PostgreSQL database integration using Entity Framework Core
- Modern .NET 9 code patterns and best practices

## Tech Stack

- .NET 9
- ASP.NET Core
- Entity Framework Core 9
- PostgreSQL
- JWT Authentication
- Scalar API for OpenAPI integration

## Project Structure

- **Controllers/** - API endpoints for authentication and protected resources
- **Data/** - Database context and configuration
- **Entities/** - Domain models representing database entities
- **Models/** - DTOs (Data Transfer Objects) for API requests/responses
- **Services/** - Business logic for authentication and token generation
- **Migrations/** - Entity Framework database migrations

## Getting Started

### Prerequisites

- .NET 9 SDK
- PostgreSQL database
- Visual Studio 2025, Visual Studio Code, or Rider

### Database Setup

The application uses PostgreSQL. Update the connection string in `appsettings.json`:

```json
"ConnectionStrings": {
  "UserDatabase": "Host=localhost; Port=5432; Database=UserDb;Username=postgres;Password=your_strong_password"
}
```

### JWT Configuration

JWT settings are configured in `appsettings.json`:

```json
"AppSettings": {
  "Token": "your-secret-token-key",
  "Issuer": "your-domain.com",
  "Audience": "your-audience.com"
}
```

**Important:** For production, ensure you use a strong secret key and store it securely.

### Run Migrations

To create the database schema:

```bash
dotnet ef database update
```

### Build and Run

```bash
dotnet build
dotnet run
```

## API Endpoints

### Authentication

- **POST /api/Auth/register** - Register a new user

  - Request: `{ "userName": "example", "password": "password123" }`
  - Response: User object

- **POST /api/Auth/login** - Login and receive a JWT token
  - Request: `{ "userName": "example", "password": "password123" }`
  - Response: JWT token string

### Protected Resources

- **GET /api/Auth** - Example protected endpoint
  - Requires: `Authorization: Bearer {token}` header
  - Response: Confirmation message

## Development

### Adding New Protected Endpoints

To create a new protected endpoint, use the `[Authorize]` attribute:

```csharp
[Authorize]
[HttpGet("protected-resource")]
public IActionResult ProtectedResource()
{
    return Ok("This is a protected resource");
}
```

### Adding New Database Entities

1. Create a new entity class in the `Entities` folder
2. Add a DbSet to `UserDbContext`
3. Create a migration: `dotnet ef migrations add YourMigrationName`
4. Update the database: `dotnet ef database update`

## Security Considerations

- Passwords are hashed using ASP.NET Core's `PasswordHasher`
- JWT tokens are validated for issuer, audience, expiration, and signature
- HTTPS is enforced in production

## License

[MIT](LICENSE)
