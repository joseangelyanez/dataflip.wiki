###Why Dataflip?

Dataflip is a tool that reads a configuration file (`dataflip.json`) that contains definitions about stored procedures in a database and generates the necessary code to execute them. As opposed to many ORM's, Dataflip will only operate on Stored Procedures and will write a readable and understandable code to execute them, this will force an application to have most of its logic in the database leading to better design and more DBA-friendly queries.

One of the advantages of using the Dataflip is its support for automatic Typescript definitions. Once it generates the code to execute a Stored Procedure it can be configured to produce files that can describe the consumption of its data on the browser by creating Typescript files that can be used in Angular components, another advantage is the generation of automatic HTML snippets that could be "copied-n-pasted" containing the definition of columns and datatypes of each automated stored procedure.

> 
Dataflip will not generate code to define Entities, instead it generates code to define the execution of a stored procedure, its results and parameters.
>

##Example.

Consider the following stored procedure.

```SQL
CREATE PROC p_GetCustomers
 @Email VARCHAR(200) = NULL
AS
BEGIN
 SELECT Id, Name, Email
 FROM Customer
END
```

And the following dataflip.json file

```json
{
 "contexts" : [ {
  "name" : "ExampleCtx",
  "namespace" : "Examples",
  "connectionString" : "connection string goes here",
  "output" : "Context.cs",
  "sprocs" : [
    {
     "name" : "p_GetCustomers",
     "method" : "GetCustomers",
     "testParams" : [ { "name" : "@Email ", "value" : "TEST : varchar" } ]
    }
  ]
 } ]
}
```

When Dataflip is run with this configuration it will produce a Context file (Whose path is defined in the "output" property of the dataflip.json file) that will contain a class that could be used in the following way.


```c#
foreach(var customer in new ExampleCtx().GetCustomers( new ExampleCtx.Parameters() { Email = "myemail@email.com" }))
{
  Console.WriteLine(customer.Name);
}
```