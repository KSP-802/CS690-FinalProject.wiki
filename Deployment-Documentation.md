# Deployment Documentation

## Requirements

- Git installed
- .NET SDK 10 installed

## Option 1 – Run from Source

git clone https://github.com/KSP-802/CS690-FinalProject.git
cd CS690-FinalProject/src/OliversLearningTracker
dotnet restore
dotnet build
dotnet run

## Option 2 – Run Tests

cd CS690-FinalProject
dotnet test CS690-FinalProject.slnx

## Option 3 – Run Prebuilt Release

1. Download the runtime zip from:
https://github.com/KSP-802/CS690-FinalProject/releases

2. Extract the zip file.

3. Open terminal in the extracted publish folder.

4. Run:

dotnet OliversLearningTracker.dll