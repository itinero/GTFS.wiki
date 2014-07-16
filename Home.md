GTFS Feed Parser
================

The implementation of this parser is deliberate kept very flexible and customizable because many GTFS feeds out there all have their specific little perks.

### A example for a compliant feed
```csharp
// create the reader.
var reader = new GTFSReader<GTFSFeed>();

// execute the reader.
var feed = reader.Read(new GTFSDirectorySource(new DirectoryInfo("path/to/feed/directory")));
```
