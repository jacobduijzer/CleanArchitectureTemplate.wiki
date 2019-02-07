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

One of the first results when searching for "Clean Architecture" online is a [blog post](http://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) from Robert C. Martin (Uncle Bob). The goal of this wiki is not to explain all ins and outs of Clean Architecture so please read his blog post. There are some other links in the [README](https://github.com/jacobduijzer/CleanArchitectureTemplate) too.

# Command Query Responsibility Segregation (CQRS)

Although Clean Architecture do not need to follow the CQRS principle, it can help keeping your code and solution clean and easier to maintain. It is often 
named as together with Domain Driven Design and Clean Architecture. 

With CQRS Commands and Queries are strictly separated. This way, a Command changes the state of the application but will not return data. A Query will return data but it will not change the state. 

- [Command Query Responsibility Segregatio (Martin Fowler)](https://martinfowler.com/bliki/CQRS.html)

In this project setup CQRS is not really used but it is possible to implement with the used package [Mediatr](https://github.com/jbogard/MediatR).

# The Mediator pattern

The mediator pattern can be used to enforce a CQRS architecture but it can also help with a clean architecture. The Mediator pattern ensures that components do not call each other directly but it defines how different objects interact with each other. 

- [Can CQRS pattern exist without mediator pattern?](https://softwareengineering.stackexchange.com/questions/371265/can-cqrs-pattern-exist-without-mediator-pattern)

The Mediator pattern can be used to implement [use cases](http://www.plainionist.net/Implementing-Clean-Architecture-UseCases/) in a clean architecture.

# The Specification pattern

The Specification pattern is a pattern that can be used to encapsulate some piece of domain knowledge into a single unit and reuse it in different parts of the code base.

- [Specification pattern: C# implementation](https://enterprisecraftsmanship.com/2016/02/08/specification-pattern-c-implementation/)

The Specification pattern is an easy way to create reusable database queries without leaking business and domain logic to outer layers. 

# An example

Let's show some code. From the controller to the domain in just a few lines of code. Although this is a fairly simple use case, it shows how thin every layer is. Just a minimum number of lines of code. 

#### The Controller
```C#
[HttpGet]
[Route("{status:bool}")]
public async Task<ActionResult<IEnumerable<ToDoItem>>> GetByStatus(bool status)
{
    var result = await mediator
        .Send(new ToDoItemsRequest(new ToDoItemsByStatus(status)))
        .ConfigureAwait(false);

    if (result != null && result.IsSuccessful)
        return result.ToDoItems.ToList();

    throw new InvalidOperationException("TODO: error handling");
}
```

#### The Request
```C#
public class ToDoItemsRequest : IRequest<ToDoItemsResponse>
{
    public readonly ISpecification<ToDoItem> Specification;

    public ToDoItemsRequest(ISpecification<ToDoItem> specification) =>
        Specification = specification;
}
```

#### The Specification
```C#
public class ToDoItemsByStatus : Specification<ToDoItem>
{
    private readonly bool status;
    public ToDoItemsByStatus(bool status) =>
        this.status = status;

    public override Expression<Func<ToDoItem, bool>> AsExpression() =>
        item => item.IsDone == status;
}
```

#### The Handler
```C#
public class ToDoItemsHandler : IRequestHandler<ToDoItemsRequest, ToDoItemsResponse>
{
    private readonly IRepository<ToDoItem> repository;

    public ToDoItemsHandler(IRepository<ToDoItem> repository) =>
        this.repository = repository;

    public async Task<ToDoItemsResponse> Handle(ToDoItemsRequest request, CancellationToken cancellationToken)
    {
        var response = await repository.GetItemsAsync(request.Specification).ConfigureAwait(false);
        if (response != null)
            return new ToDoItemsResponse(response);

        return new ToDoItemsResponse(false);
    }
}
```

#### The Repository
```C#
public async Task<IEnumerable<TEntity>> GetItemsAsync(ISpecification<TEntity> specification) =>
    await dbContext
    .Set<TEntity>()
    .ExeSpec(specification)
    .ToListAsync()
    .ConfigureAwait(false);

```

# Unit testing

// TODO

# Integration testing

// TODO

# Links

- [A Clean Architecture (Uncle Bob)](http://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

- [Command Query Responsibility Segregatio (Martin Fowler)](https://martinfowler.com/bliki/CQRS.html)

- [Can CQRS pattern exist without mediator pattern?](https://softwareengineering.stackexchange.com/questions/371265/can-cqrs-pattern-exist-without-mediator-pattern)

- [Implementing Clean Architecture - What is a use case?](http://www.plainionist.net/Implementing-Clean-Architecture-UseCases/)

- [Mediatr](https://github.com/jbogard/MediatR)


