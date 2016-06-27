###Why Dataflip?

Dataflip is a tool that reads a configuration file (`dataflip.json`) that contains definitions about store procedures in a database and generates the code necessary to execute them. As opposed to many ORM's, Dataflip will only operate on Store Procedures and will write a readable and understandable code to execute them, this will force an application to be written strictly using Store Procedures leading to better design and more DBA-friendly queries.

> 
Dataflip will not generate code to define Entities, instead it generates code to define the execution of a store procedure, its results and parameters.
>

##Example.

Consider the following store procedure.

```SQL
CREATE PROC p_GetCustomers
 @Email VARCHAR(200) = NULL
AS
BEGIN
 SELECT Id, Name, Email
 FROM Customer
END
```

and the following dataflip.json file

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

Will produce a class that could be used using the following.


```c#
foreach(var customer in new ExampleCtx().GetCustomers( new ExampleCtx.Parameters() { Email = "myemail@email.com" }))
{
  Console.WriteLine(customer.Name);
}
```


