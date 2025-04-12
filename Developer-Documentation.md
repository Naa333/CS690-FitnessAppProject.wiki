This document is about how to replicate the development environment for this project.

### 1. Install .NET SDK 
 On your development machine, install the .NET 8.0 SDK. Download from `https://dotnet.microsoft.com/download`.

### 2. Get the Code: 
Clone the project repository using Git:
`git clone https://github.com/Naa333/CS690-FitnessAppProject`

### 3. Testing
 * Use this command to navigate to the project directory: `cd FitnessAppProject`.
 * Run the test command: `dotnet test`

If you can see the tests passing, you have successfully developed the environment.

### 4. Running
*  Go inside the project directory
*  `cd FitnessAppProject` CD into solution
*  `cd Fitness` CD into project
*  `dotnet run`

### 5. Development
The repository is protected, so you can not directly commit to the main branch. Please follow these steps to contribute to the project:

+ Create a branch
+ Make your changes
+ Test locally and make sure they pass
+ Commit/push your branch
+ Create a pull request

### 6. Making a release
* Inside the solution directory, run `dotnet publish`
* CD into the release directory `cd Fitness/bin/Release/net8.0/` 
* Run `dotnet Fitness.dll` to ensure that all the required files are present.
* Navigate back to the solution directory and run `zip -r FitnessAppProject.zip *` to create the zip file of the executables.
* Create a new release in GitHub with the appropriate version number and notes.