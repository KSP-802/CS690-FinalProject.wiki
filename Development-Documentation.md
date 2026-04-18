# Development Documentation

## Project Overview

Oliver’s Learning Tracker is a .NET 10 console application written in C#.

The final version includes:
- full requirement-phase functionality
- modular design
- automated tests
- release packaging

## Modular Structure

### Models
- Book.cs
- Article.cs
- ReadingSession.cs
- Category.cs (if added)
- Goal.cs / Statistics model (if added)

### Services
- LibraryService.cs
- ReadingService.cs
- CategoryService.cs (if added)
- GoalService.cs / StatisticsService.cs (if added)

### UI
- Menu.cs

### Program
- Program.cs controls application flow and calls the service layer.

## Testing

The project includes a separate test project:

- OliversLearningTracker.Tests

Tests cover:
- LibraryService
- ReadingService
- Menu
- any added category/goal/statistics services

## How to Build

cd CS690-FinalProject
dotnet restore
dotnet build

## How to Run Tests

dotnet test CS690-FinalProject.slnx

## How to Run the Application

dotnet run --project src/OliversLearningTracker/OliversLearningTracker.csproj

