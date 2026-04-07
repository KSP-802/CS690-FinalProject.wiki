# Development Documentation

Project Overview

Oliver's Learning Tracker is a .NET 10 console application written in C#.

It helps users:

• Track books
• Save learning articles
• Log reading sessions

---------------------------------

## Project Structure

src/OliversLearningTracker

### Models
- Book.cs
  - Represents a book stored in the reading list.
- Article.cs
  - Represents an article saved for later learning.
- ReadingSession.cs
  - Stores start time, end time, and pages read.

### Services
- LibraryService.cs
  - Handles:
    - AddBook
    - ViewBooks
    - DeleteBook
    - SearchBooks
    - AddArticle
    - ViewArticles

- ReadingService.cs
  - Handles:
    - StartSession
    - EndSession
    - GetSessions
    - GetTotalPagesRead

### UI
- Menu.cs
  - Displays the console menu

### Program
- Program.cs
  - Connects the menu to the service layer and controls application flow

## Modular Design

Version 2 separates the application into modules.

This improves:
- readability
- maintainability
- testing
- organization

Instead of placing all logic in Program.cs, Version 2 separates:
- data models
- business logic
- menu display

---------------------------------

How to Set Up Development Environment

1 Clone the repository

git clone https://github.com/KSP-802/CS690-FinalProject.git

2 Navigate to the project

cd CS690-FinalProject/src/OliversLearningTracker

3 Build the project

dotnet build

4 Run the application

dotnet run

---------------------------------

Create a Release on GitHub

1. Open your repository in GitHub:
https://github.com/KSP-802/CS690-FinalProject

2. On the right side of the repository page, locate the "Releases" section.

3. Click:
Create a new release

4. In the Tag field enter:

v2.0.0

5. In the Release title field enter:

Version 2.0.0 – Modular and Tested Update

6. In the description box paste:

Version 2.0.0 introduces modular structure and additional functionality.

New modules:
- LibraryService
- ReadingService
- Menu

Additional functional requirements:
- Delete Book
- Search Books
- View Reading History
- View Total Pages Read

Documentation updated:
- User Documentation
- Development Documentation
- Deployment Documentation

Tests added for:
- LibraryService
- ReadingService
- Menu

7. If you created a zip file or published executable, drag it into the Attach binaries area.

8. Click:
Publish release

Example:

v2.0.0

## Testing Instructions

Version 2 includes a separate test project:

- `OliversLearningTracker.Tests`

This test project contains unit tests for the main modules of the application:

- `LibraryServiceTests.cs`
- `ReadingServiceTests.cs`
- `MenuTests.cs`

### What is being tested

#### LibraryService
Tests verify:
- books can be added
- books can be deleted
- book search returns correct matches

#### ReadingService
Tests verify:
- a reading session can be started
- ending a session without an active session returns the correct message
- ending an active session saves the session correctly
- total pages read is calculated correctly

#### Menu
Tests verify:
- the menu class can be created successfully

---

### How to run tests

1. Open terminal
2. Navigate to the repository root:

```bash
cd CS690-FinalProject

dotnet test CS690-FinalProject.slnx

