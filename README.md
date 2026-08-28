# Task Manager API

REST API для управління завданнями, побудований на ASP.NET Core з використанням Entity Framework Core.

## Технології
- ASP.NET Core Web API (.NET 10)
- Entity Framework Core
- SQLite
- Swagger / OpenAPI

## Функціонал
Повний набір CRUD-операцій:
- **GET** `/api/tasks` — отримати список усіх завдань
- **POST** `/api/tasks` — створити нове завдання
- **PUT** `/api/tasks/{id}` — оновити існуюче завдання
- **DELETE** `/api/tasks/{id}` — видалити завдання

## Структура проєкту
- `Models/TaskItem.cs` — модель даних завдання
- `Data/AppDbContext.cs` — контекст бази даних (Entity Framework)
- `Controllers/TasksController.cs` — контролер з бізнес-логікою

## Запуск проєкту
1. Клонувати репозиторій
2. Відкрити у Visual Studio
3. Виконати команди в Package Manager Console:
   Add-Migration InitialCreate
   Update-Database
5. Запустити проєкт (F5)
6. Відкрити `/swagger` для тестування API
