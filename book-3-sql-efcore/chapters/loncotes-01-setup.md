# :book: Loncotes County Library

The Loncotes County Library has hired us to build a new web application to manage their patrons, materials, and checkouts. We will be building the app to be used with their existing database, but you will need to create your own for local development based on the data model of the library's. Eventually, the app will be used by patrons and librarians, but a pilot program for the first version will only be used by the librarians.

This is the ERD for the library's database:
<br>

![Loncotes ERD](../../assets/loncotes-erd.png)

## Setting up the project

1. Use the [instructions](./creekriver-01-setup.md#creating-the-project) from the Creek River Project to create a new web api project called `LoncotesLibrary`, with a database called `LoncotesLibrary`.
    > :bulb: When you get to the `dotnet user-secrets set` step in those instructions, don't reuse `CreekRiverDbConnectionString` as the key, pick a new key name for this project instead (e.g. `LoncotesLibraryDbConnectionString`), and use that same key later when you read it with `builder.Configuration` in `Program.cs`. It's an easy step to miss when copy-pasting, the connection string's `Database=` value is right there to remind you to update it, but the key name right next to it isn't.
1. Use the ERD to [create models](./creekriver-01-setup.md#models) for the application. Remember that nullable types that are marked as `NOT NULL` (`NN` on this ERD image) require the `[Required]` attribute to be not nullable when you run the database migration. Also remember that nullable `DateTime`s should have the type `DateTime?`.
1. Use _composition_ to add properties to the models that store related data. For example: A checkout has a `MaterialId` property for the foreign key. Add a `Material` property to store the related data associated with that foreign key.
1. Create DTO classes that correspond to each of the database models.
1. Use the [DbContext exercise](./creekriver-02-db-context.md) from Creek River as a guide to creating the `LoncotesLibraryDbContext` class (this class needs to _inherit_ the `DbContext` class), as well as adding the configuration to `Program.cs` to use EF Core and Npgsql. 
1. Use `OnModelCreating` to seed the database. 
    - Have at least 3 material types (book, periodical, CD, etc...) `CheckoutDays` represents the number of days the material can be checked out before it is overdue. 
    - At least 2 Patrons
    - At least 5 Genres (SciFi, History, etc...)
    - At least 10 Materials
    - You do not need to have any checkouts initially. 
1. Once the configuration and `LoncotesCountyDbContext` class are correct (be careful about copy-paste without updating the code correctly!), you can create the initial migration and create the database with the terminal commands. 

Up Next: [Basic Features](./loncotes-02-basic-features.md)
