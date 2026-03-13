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

Example:

v1.0.0