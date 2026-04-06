# Development Documentation

Project Overview

Oliver's Learning Tracker is a .NET 10 console application written in C#.

It helps users:

• Track books
• Save learning articles
• Log reading sessions

---------------------------------

Project Structure

src/OliversLearningTracker

Program.cs
Handles menu navigation and application flow.

Book.cs
Represents a book stored in the reading list.

Article.cs
Represents an online article saved for later learning.

ReadingSession.cs
Tracks reading time and pages read.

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

Creating a Release

1 Commit all changes

git add .
git commit -m "Update"

2 Push to GitHub

git push origin main

3 Create a release on GitHub

Navigate to:

GitHub → Releases → Create New Release

## 4 Create a Release on GitHub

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