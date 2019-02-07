A dotnet core template to start a clean architecture project. There are many ways of implementing Clean Architecture and the aim of this project is simple: help people to get an idea of the project setup. 

# Setup

To install the template so you can use it with `dotnet new`, open a command prompt and type the following command:

```
dotnet new --install JacobsApps.CleanArchitectureProjectTemplate.CSharp 
```
This will install the new template. The next step is to start a new project:

```
dotnet new  cleanarchitectureproject -n SomeFancyNamespace
```
# The new project

After creating a `cleanarchitectureproject` a solution will be created with a number of projects:

![Screenshot of the new project](artwork/somefancyproject.png)

Please read the other pages in this wiki to learn more about the different projects. For now, just start the project and look around. There are two "UI's" for this project: an MVC.NET project and an WebApi project.

# Clean Architecture

One of the first results when searching for "Clean Architecture" online is a [blog post](http://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) from Robert C. Martin (Uncle Bob). 