Welcome to the daab wiki!

# What is DAAB?

The **Data Access Application Block (DAAB)** abstracts the actual database you are using, and exposes a series of methods that make it easy to access that database to perform common tasks. It is designed to simplify the task of calling stored procedures, but also provides full support for the use of parameterized SQL statements. As an example of how easy the block is to use, when you want to fill a DataSet you simply create an instance of the appropriate Database class, use it to get an appropriate command instance (such as DbCommand), and pass this to the ExecuteDataSet method of the Database class. You don't need to create a DataAdapter or call the Fill method. The ExecuteDataSet method manages the connection, and carries out all the tasks required to populate your DataSet. In a similar way, the Database class allows you to obtain a DataReader, execute commands directly, and update the database from a DataSet. The block also supports transactions to help you manage multiple operations that can be rolled back if an error occurs.

In addition to the more common approaches familiar to users of ADO.NET, the Data Access block also provides techniques for asynchronous data access for databases that support this feature, and provides the ability to return data as a sequence of objects suitable for client-side querying using techniques such as Language Integrated Query (LINQ). However, the block is not intended to be an Object/Relational Mapping (O/RM) solution. It uses mappings to relate parameters and relational data with the properties of objects, but does not implement an O/RM modeling solution.

## How do I use DAAB?

Official releases are available via [Nuget](http://www.nuget.org/packages/EnterpriseLibrary.Data/). You can also head to [msdn.com/entlib](http://msdn.microsoft.com/en-us/library/dn440726(v=pandp.60).aspx) for additional information, documentation, videos, and hands-on labs.

If you want to try out the latest changes that have not been officially released yet, signed interim builds of the DAAB code base will be made available via myget.org gallery.

## What is going on?

We use the Issue Tracker for updating the product backlog (both feature requests and bugs).
