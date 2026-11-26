# Sales Management System

A C# console project I wrote to practice object-oriented design properly. It models employees, customers, products and orders, and the demo prints payroll, an order flow and payment examples.

It started as a messy student draft with several bugs, so part of the work was fixing those (see below).

## Design

- `Employee` is an abstract class. `Manager`, `Hr`, `Developer` and `SalesEmployee` each calculate their own salary.
- Small interfaces (`IApprovable`, `IReportable`, `INotifiable`) so a role only has the abilities it needs.
- Repository pattern: `CustomerService` talks to `ICustomerRepository`, and I can swap the database version for the in-memory one without touching it.
- Strategy pattern for payments: cash, credit card, bank transfer.
- `Order` moves Pending, Confirmed, Paid. Invalid jumps throw.
- `Database` owns the collections and only exposes read-only lists.

```
Domain/          entities, interfaces, payment strategies
Application/     CustomerService
Infrastructure/  Database, repositories
Program.cs       demo runner
```

## Bugs I fixed from the first draft

- `Customer.Phone` setter assigned itself, which caused a stack overflow. Same bug on `Product.Price` and `StockQuantity`.
- `OrderItem` multiplied by quantity twice, so every invoice was wrong.
- Mismatched `Id` / `ID` names, a stray brace that stopped the build, and no `Program.cs`.
- `Console.WriteLine("error")` replaced with real exceptions.

## Run it

```bash
dotnet run
```

Mahmoud Saleh
