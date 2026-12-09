# A Tour of Bianca's Bike Shop
In this exercise we will introduce the concept of a controller and how to add controller methods to create endpoints with routes. Depending on how you like to work, you will read this carefully now, or skim it. Some like to have all the details up front, and others like to learn them later after working through the exercises. After you finish Bianca's exercises, come back to these tour exercises again to solidify your conceptual understanding. 

## `Program.cs`
This file is generally very different from previous books, and this is partially because of all of the authentication logic that wasn't there before (we'll look at that in the next exercise.) Notice, however, that there are no endpoints. Instead, that is all replaced with one statement:
``` csharp
app.MapControllers();
```
This tells ASP.NET that we want to use controllers to create endpoints, and the framework is able to discover those controllers in our code. 

## What's a controller? 
First, a controller is a _class_. A controller class contains methods that are the _handlers_ for the endpoints of the API.  In web APIs the controllers _inherit_ many of the properties and methods we will use from the `ControllerBase` class. Take a look at the `BikeController`:
> BikeController.cs
``` csharp
[ApiController]
[Route("api/[controller]")]
public class BikeController : ControllerBase
{
    private BiancasBikesDbContext _dbContext;

    public BikeController(BiancasBikesDbContext context)
    {
        _dbContext = context;
    }

    [HttpGet]
    [Authorize]
    public IActionResult Get()
    {
        return Ok(_dbContext
            .Bikes
            .Select(b => new BikeDTO
            {
                Id = b.Id,
                Brand = b.Brand,
                Color = b.Color,
                BikeTypeId = b.BikeTypeId,
                OwnerId = b.OwnerId
            })
            .ToList());
    }
}
```
This class has a number of _attributes_ on it and on the methods that you haven't seen before:
1. All controllers in your program should be _decorated_ with the `ApiController` attribute, and should _inherit_ `ControllerBase`. 
1. A controller contains all of the endpoints for a specific resource. In this case, all endpoints related to the Bikes resource. Usually you will have one controller for each resource available in the API. 
1. The `BikeController` class also has a `Route` attribute. This tells the framework what route segment should be associated with all of the endpoints in the controller. In this case, `"api/[controller]"` tells the framework to use the first part of the controller name ("Bike") to create the route. So all of the endpoints in this controller will have URLs that start with `"/api/bike"` (it is case insensitive)
1. Finally, the `Get` method is an endpoint. The `Ok` method that gets called inside `Get` will create an HTTP response with a status of `200`, as well as the data that's passed in. It is decorated with the `HttpGet` attribute to mark it as a `GET` endpoint, but is technically unnecessary as `GET` is the default. `Authorize` will be covered in the next exercise. 
1. The `Get` method's return type is `IActionResult`. The `I` at the start of that name is a convention that tells you it's an _interface_. An interface is a type that works like a contract: it defines what a class must be able to do, without saying how it does it. `Ok`, `NotFound`, `BadRequest` and the other response methods that the controller inherits from `ControllerBase` all return classes that implement `IActionResult`, which is why one endpoint can return any of them. To learn how to build interfaces of your own, see the [Interfaces](./explorer-interfaces-01-intro.md) explorer exercise.
1. You've already seen `BikeDTO` and the rest of this project's DTOs back in book 2 and book 3, they work exactly the same way here. `Select` projects each `Bike` entity into its `BikeDTO`, giving you full control over the exact shape of the JSON response.

## 🔍 Additional Materials
1. [ControllerBase class](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.controllerbase?view=aspnetcore-10.0)
1. [ApiController Attribute](https://learn.microsoft.com/en-us/aspnet/core/web-api/?view=aspnetcore-10.0#apicontroller-attribute-1)

Up Next: [Bianca's Tour II: Auth](./biancas-03-auth.md)
