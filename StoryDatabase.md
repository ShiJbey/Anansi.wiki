# The StoryDatabase

*RePraxis* is Calypso's built-in simulation database and query language. It is an adapted implementation of the Praxis exclusion logic language used to power the *Versu* social simulation and interactive storytelling engine. All data that needs to be queryable from the Ink scripts should be represented within the database.

Calypso has a `StoryDatabase` MonoBehavior that handles visualizing the current data within the database. It wraps a `RePraxisDatabase` instance and provides a Unity-friendly way of interacting with the database.

`RePraxisDatabase` instances provide users with a Dictionary-like interface in which they can add or modify entries from the database using the bracketed-indexing syntax. See examples below.

```csharp
// Create a new instance of the database
var db = new RePraxisDatabase();

// Add new entries to the database

// Change the values in the database

// Remove values from the database
```

## Database Sentences



## Database Queries

The core benefit of using *RePraxis* over a standard C# Dictionary is the query capabilities. Users can check certain sentences ae present in the database and use variable to bind certain parts of a sentence.
