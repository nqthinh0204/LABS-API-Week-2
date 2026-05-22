# Mini Bookstore Catalog MVC

## Introduction

This project is a simple ASP.NET Core MVC application developed for Lab02.
The application simulates a mini bookstore catalog system used to manage books and monitor inventory status.

The project demonstrates:

* MVC Architecture
* Controllers
* Services
* ViewModels
* Razor Views
* Routing
* Basic inventory statistics

---

## Technologies Used

* ASP.NET Core MVC
* C#
* Razor Syntax
* Bootstrap
* CSS

---

## Project Structure

```text id="rm7m8u"
Controllers/
Models/
Services/
ViewModels/
Views/
wwwroot/
```

---

## Main Features

### Book Catalog

* Display list of books
* Show:

  * ISBN
  * Title
  * Author
  * Category
  * Price
  * Quantity
  * Inventory status

### Book Detail

* Display detailed information of a selected book
* Show inventory value
* Show restock suggestion
* Show last updated time

### Inventory Statistics

* Total number of books
* Total quantity
* Total inventory value
* Out of stock books
* Low stock books

### Additional MVC Actions

* JSON response
* Redirect action
* 404 NotFound demo

---

## MVC Flow

```text id="mg8c9d"
User Request
    ↓
Controller
    ↓
Service
    ↓
ViewModel
    ↓
View (Razor)
    ↓
HTML Response
```

---

## How to Run

1. Open the project in Visual Studio or VS Code
2. Restore NuGet packages
3. Run the project:

```bash id="9n50h2"
dotnet run
```

4. Open browser:

```text id="s9jtyk"
https://localhost:xxxx
```

---

## Author

* Nguyen Quang Thinh
* ASP.NET Core MVC Lab02
