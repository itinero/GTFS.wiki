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

### An example for 'De Lijn'

De Lijn (http://www.delijn.be/) is a bus company in Belgium. They don't release their feeds as opendata but you can get them on request.

Their GTFS files have some problems for example there are lines where there are comma's in the values and the date format is non-standard. The following code sample shows how to handle this.

```csharp
// create the reader.
var reader = new GTFSReader<GTFSFeed>(false);
// remove 'extra' commas that occur between quotes.
reader.LinePreprocessor = (line) =>
{
    var lineChars = line.ToCharArray();
    bool between = false;
    for (int idx = 0; idx < line.Length; idx++)
    {
        var curChar = lineChars[idx];
        if (curChar == '"')
        {
            between = !between;
        }
        else if(between && curChar == ',')
        {
            Console.WriteLine(line);
            lineChars[idx] = ' ';
        }
    }
    return new string(lineChars);
};
// read the date time format.
reader.DateTimeReader = (dateTime) => {
    return DateTime.ParseExact(dateTime, "yyyyMMdd", System.Globalization.CultureInfo.InvariantCulture);
};

// execute the reader.
var feed = reader.Read(new GTFSDirectorySource(new DirectoryInfo("path/to/feed/directory")));
```