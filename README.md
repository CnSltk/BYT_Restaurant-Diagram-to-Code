# Restaurant Management System: UML to Code 🍽️

A **C# / .NET 8** project that turns a UML class diagram of a restaurant into working code, with a full set of unit tests.

Made for the BYT course at PJATK.

## What it models
| Area | Classes |
|---|---|
|  Staff | `Staff` (Manager, Cashier, Chef, Head Chef), `FullTime`, `PartTime`, `ShiftAssociation`, `SignatureDish` |
|  Menu | `Menu`, `MenuItems`, `Ingredient` |
|  Orders | `Order`, `Customer`, `Payment`, `Delivery`, `Quantity` |
|  Restaurant | `Restaurant`, `Table` |

## UML concepts implemented
- **Inheritance:** different staff types and full-time / part-time employees
- **Associations:** e.g. a manager manages staff, chefs work with ingredients, links that update on both sides
- **Composition:** a restaurant and its tables (tables are created through the restaurant)
- **Class extents:** each class keeps a list of all its objects
- **Persistence:** extents can be saved to and loaded from **JSON**
- **Validation:** invalid data (empty names, negative salaries, a manager managing themselves, etc.) throws clear errors

## Tests
**110+ NUnit tests**, split by topic: associations, inheritance, staff types, menu, restaurant and more.

## Run it
```bash
dotnet build
dotnet test
```
