This document is about how to replicate the development environment for this project.

### SDKs & Tools
* Install .NET SDK Version 8 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download) or through packages in your Linux distro
* Install Git from the official page [GIT](https://git-scm.com/) or through packages in your Linux distro

### Clone the repository in your local
* Run the following command to clone it in your local
  * `git clone https://github.com/khuraibet/CS690-FinalProject`

### Testing
* CD into the solution folder
  * `cd FinalProject`
* Run the test command
  * `dotnet test`
* If you can see the tests passing, you successfully have the development environment.

### Running
* Go inside the project directory
  * `cd FinalProject`
  * `cd Final`
  * `dotnet run`

### Development
The repository is protected so you cannot directly commit to the main branch. Please follow the steps to contribute to the project: 
* Create a branch
* Make your changes
* Test locally and make sure they pass
* Commit/push your branch
* Create a pull request

### Making a release
* Inside the solution directory
  * `dotnet publish`
  * Copy/paste `recipes.txt` to the publish folder noted in the output of the command
  * `zip -r FinalProject.zip *` to create the zip file of executables
* Create a new release in GitHub with the appropriate version number and notes