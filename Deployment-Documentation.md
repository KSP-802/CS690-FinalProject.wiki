# Deployment Documentation

Oliver's Learning Tracker is a .NET 10 console application that can be run either by building from source or by running a published executable.

Requirements

• .NET SDK 10 installed
• Git installed

---------------------------------

Option 1 – Run From Source Code

1. Clone the repository

git clone https://github.com/KSP-802/CS690-FinalProject.git

2. Navigate to the project folder

cd CS690-FinalProject/src/OliversLearningTracker

3. Restore dependencies

dotnet restore

4. Build the application

dotnet build

5. Run the application

dotnet run

6. Run the tests

dotnet test

This command should display that all tests passed successfully.

The tests verify:
- Book management functions
- Reading session functions
- Menu display functions

---------------------------------

## Option 2 – Run Using Published Executable

1. Open the Releases page:

https://github.com/KSP-802/CS690-FinalProject/releases

2. Download the Version 2 release zip file:
v2.0.0

3. Extract the downloaded zip file.

4. Open terminal in the extracted folder.

5. Run:

dotnet OliversLearningTracker.dll

---------------------------------

This will start the console menu where users can:
- manage books
- delete books
- search books
- save articles
- track reading sessions
- view reading history
- view total pages read

---------------------------------

## Option 3 – Run Using Prebuilt Application (Recommended)

1. Download the release:
https://github.com/KSP-802/CS690-FinalProject/releases

2. Extract the zip file

3. Navigate to the publish folder

4. Run the application:

dotnet OliversLearningTracker.dll