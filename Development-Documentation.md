Project Overview

Oliver's Learning Tracker is a .NET 10 console application developed in C#. The goal of the project is to provide a simple tool for organizing reading materials and tracking reading progress.

Architecture

The system currently consists of a single console application containing the following classes:

Program.cs
Contains the application workflow and menu logic.

Book.cs
Represents a book stored in the reading list.

Article.cs
Represents an online article saved for later reading.

ReadingSession.cs
Represents a reading session with start time, end time, and pages read.

Data Storage

For Iteration 1, all data is stored in memory using lists:
- List<Book>
- List<Article>
- List<ReadingSession>

Future iterations could introduce persistent storage such as JSON files or a database.