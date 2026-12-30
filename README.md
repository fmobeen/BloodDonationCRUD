# Blood Donation CRUD API

A REST API for managing blood donor candidates: create, read, update and delete records.

## Tech Stack

- C# / ASP.NET Core (.NET 9)
- Entity Framework Core 9
- SQLite

## Data Model

Each candidate has `id`, `fullName`, `mobile`, `email`, `age`, `bloodGroup` and `address`.

## API Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/DCandidate` | List all candidates |
| `GET` | `/api/DCandidate/{id}` | Get one candidate |
| `POST` | `/api/DCandidate` | Create a candidate |
| `PUT` | `/api/DCandidate/{id}` | Update a candidate |
| `DELETE` | `/api/DCandidate/{id}` | Delete a candidate |

## Getting Started

Requires the .NET 9 SDK.

```bash
cd BloodDonation
dotnet run
```

The API listens on http://localhost:5171. The connection string is in `appsettings.json` (`Data Source=DonationDB.db`).

Example request:

```bash
curl -X POST http://localhost:5171/api/DCandidate \
  -H "Content-Type: application/json" \
  -d '{"fullName":"Test Donor","mobile":"000-000-0000","email":"donor@example.com","age":30,"bloodGroup":"O+","address":"123 Example St"}'
```

## Project Structure

```text
BloodDonation/
├── Controllers/   # DCandidateController
├── Models/        # entity and database context
├── Migrations/    # EF Core migrations
└── Program.cs     # application setup
```
