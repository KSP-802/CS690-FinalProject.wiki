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

---------------------------------

Option 2 – Run Using Published Executable

1. Download the release from GitHub

https://github.com/KSP-802/CS690-FinalProject/releases

2. Extract the downloaded zip file.

3. Navigate to the extracted folder.

4. Run the application

dotnet OliversLearningTracker.dll

---------------------------------

This will start the console menu where users can manage books, articles, and reading sessions.