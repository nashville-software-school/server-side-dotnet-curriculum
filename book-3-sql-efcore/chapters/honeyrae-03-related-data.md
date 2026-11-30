# Getting an Employee with their ServiceTickets
In this exercise we will cover getting an employee by id with their service tickets, which come from a separate table.

## Replacing the `/api/employees/{id}` endpoint
Replace your current endpoint with this:
``` csharp
app.MapGet("/api/employees/{id}", (int id) =>
{
    Employee employee = null;
    using NpgsqlConnection connection = new NpgsqlConnection(connectionString);
    connection.Open();
    using NpgsqlCommand command = connection.CreateCommand();
    command.CommandText = "SELECT * FROM Employee WHERE Id = @id";
    // use command parameters to add the specific Id we are looking for to the query
    command.Parameters.AddWithValue("@id", id);
    using NpgsqlDataReader reader = command.ExecuteReader();
    // We are only expecting one row back, so we don't need a loop!
    if (reader.Read())
    {
        employee = new Employee
        {
            Id = reader.GetInt32(reader.GetOrdinal("Id")),
            Name = reader.GetString(reader.GetOrdinal("Name")),
            Specialty = reader.GetString(reader.GetOrdinal("Specialty"))
        };
    }
    return employee;
});
```
### Comparing this endpoint with  `GET` `/api/employees`
This code block largely follows the same patterns as the previous endpoint. We need to create a connection, open it, and create a command. 

The command text is different, because we are using a `WHERE` clause to find only one employee. But each time this endpoint receives a request, there could be a different `id` passed into the URL. Because of this, we need to use _parameters_ to allow us to put a different `id` in the SQL query each time. `@id` is the parameter we put in the query as a placeholder for the eventual value that will go there before the query is executed. The SQL command object has a `Parameters` property, and there is a method that let's us set the value for a parameter by name called `AddWithValue`. Finally, we use an `if` instead of `while` to check for data, because we only need the data reader to check for one row (because this query can only return a maximum of one row - ids are unique, so the `WHERE` clause can only return a maximum of one employee).  

### Adding `ServiceTicket`s to the `Employee` object
Test the endpoint in Yaak. It should work, but the `serviceTickets` is `null`. Let's fix that!

1. Before touching any C#, let's write and test the new query itself. Open a new query window in pgAdmin and paste in this query (everything between the quotes below is SQL, leave off the `command.CommandText = @"` and the trailing `";`, those are C#, not SQL), replacing `@id` with the id of an employee you know is assigned to more than one ticket. Look at your `ServiceTicketEmployee` table in pgAdmin if you're not sure which employee id that is. If none of your employees happen to be assigned to more than one ticket, that's fine, any employee id still works, you'll just get back one row (or a single row of `NULL`s, if that employee has no tickets at all) instead of several:
```csharp
 command.CommandText = @"
        SELECT 
            e.Id,
            e.Name, 
            e.Specialty, 
            st.Id AS serviceTicketId, 
            st.CustomerId,
            st.Description,
            st.Emergency,
            st.DateCompleted 
        FROM Employee e
        LEFT JOIN ServiceTicketEmployee ste ON ste.EmployeeId = e.Id
        LEFT JOIN ServiceTicket st ON st.Id = ste.ServiceTicketId
        WHERE e.Id = @id";
```
If you picked an employee with more than one ticket, notice that we now get back multiple rows instead of one, the employee data is duplicated in each row, and the service ticket data is unique. Keep this query window open, you'll want to compare against it again in a moment.

2. Now go back to the `/api/employees/{id}` endpoint you just wrote above, and replace its `command.CommandText` line with this same query. Notice we are using `@` in front of the string to allow a multi-line string. Second, an `Employee` and a `ServiceTicket` aren't directly connected to each other anymore, they're only connected through the `ServiceTicketEmployee` join table, so we need two `LEFT JOIN`s to get from one to the other: one to find the join rows for this employee, and a second to use those join rows to find the actual tickets. We are also using an alias to distinguish between the `Id` of an `Employee` and the `Id` of a `ServiceTicket`.

3. If, potentially, we will have more than one row in the results, we need to replace the same endpoint's `if (reader.Read())` block with a `while` loop:
``` csharp
while (reader.Read())
{
    if (employee == null)
    {
        employee = new Employee
        {
            Id = reader.GetInt32(reader.GetOrdinal("Id")),
            Name = reader.GetString(reader.GetOrdinal("Name")),
            Specialty = reader.GetString(reader.GetOrdinal("Specialty")),
            ServiceTickets = new List<ServiceTicket>() //empty List to add service tickets to
        };
    }
}
```
Inside the loop, we have an `if` to catch whether we've already set the employee data or not (basically, is this the first row or not). Remember, every row in these results will have the same employee data, which we only want to save once, the first time we come across it. 

Second, when we create the employee object, we add an empty `List<ServiceTicket>` as the value of `ServiceTickets` so that we have a place to store all of the service ticket data in each row.

At this point, if you restart the debugger and test the endpoint in Yaak, it won't error, but `serviceTickets` will come back as an empty array `[]` instead of `null`. That's expected, we're not adding anything to that list yet, that's the next step.

4. Finally, we need to check to see if there is service ticket data in any given row (if the employee has no service tickets, we will get back one row with `NULL`s for the service ticket columns), and then add a service ticket to the employee's `ServiceTickets` collection. The whole endpoint will look like this: 

``` csharp
app.MapGet("/api/employees/{id}", (int id) =>
{
    Employee employee = null;
    using NpgsqlConnection connection = new NpgsqlConnection(connectionString);
    connection.Open();
    using NpgsqlCommand command = connection.CreateCommand();
    command.CommandText = @"
        SELECT 
            e.Id,
            e.Name, 
            e.Specialty, 
            st.Id AS serviceTicketId, 
            st.CustomerId,
            st.Description,
            st.Emergency,
            st.DateCompleted 
        FROM Employee e
        LEFT JOIN ServiceTicketEmployee ste ON ste.EmployeeId = e.Id
        LEFT JOIN ServiceTicket st ON st.Id = ste.ServiceTicketId
        WHERE e.Id = @id";
    // use command parameters to add the specific Id we are looking for to the query
    command.Parameters.AddWithValue("@id", id);
    using NpgsqlDataReader reader = command.ExecuteReader();
    // We are only expecting one row back, so we don't need a loop!
    while (reader.Read())
    {
        if (employee == null)
        {
            employee = new Employee
            {
                Id = reader.GetInt32(reader.GetOrdinal("Id")),
                Name = reader.GetString(reader.GetOrdinal("Name")),
                Specialty = reader.GetString(reader.GetOrdinal("Specialty")),
                ServiceTickets = new List<ServiceTicket>() //empty List to add service tickets to
            };
        }
        // reader.IsDBNull checks if a column in a particular position is null
        if (!reader.IsDBNull(reader.GetOrdinal("serviceTicketId")))
        {
            employee.ServiceTickets.Add(new ServiceTicket
            {
                Id = reader.GetInt32(reader.GetOrdinal("serviceTicketId")),
                CustomerId = reader.GetInt32(reader.GetOrdinal("CustomerId")),
                Description = reader.GetString(reader.GetOrdinal("Description")),
                Emergency = reader.GetBoolean(reader.GetOrdinal("Emergency")),
                // Npgsql can't automatically convert NULL in the database to C# null, so we have to check whether it's null before trying to get it
                DateCompleted = reader.IsDBNull(reader.GetOrdinal("DateCompleted")) ? null : reader.GetDateTime(reader.GetOrdinal("DateCompleted"))
            });
        }
    }
     // Return 404 if the employee is never set (meaning, that reader.Read() immediately returned false because the id did not match an employee)
    // otherwise 200 with the employee data
    return employee == null ? Results.NotFound() : Results.Ok(employee);
});
```

Test the endpoint to make sure that you get the employee along with their service tickets in the results. 

The second `if` in the `while` loop is checking to see whether that row includes `ServiceTicket` data. We could choose any required column to check, but the service ticket `Id` column is as good as any to see if the row contains ticket data. If we find that there is data, we add a service ticket to the employee's `ServiceTickets` List.

## Summary
As you can see, this is quite a lot of code inside the handler. But it's important to note all the things that this code is doing:
- Managing a connection to the database (over the network)
- Sending a SQL query to get data
- _Parsing_ that tabular data into strongly-typed .NET objects that our .NET API understands
- Returning that data in the HTTP response as JSON.  

If you are having a hard time understanding _why_ the `while` and `if` statements are necessary, take another look at the results of this query in the pgAdmin query window from step 1. The reader object will go through that same table of results row-by-row, one row per iteration of the `while` loop. Think about what needs to be done with each row, and try to map that to the code in the handler above. 

Up Next: [Creating and Updating an Employee](./honeyrae-04-create.md)

## 🔍 Additional Materials

1. [`using` statement](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using)
1. [database connection](https://en.wikipedia.org/wiki/Database_connection)
1. [Npgsql documentation](https://www.npgsql.org/index.html)