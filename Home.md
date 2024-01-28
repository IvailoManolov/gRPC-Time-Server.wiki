# ## ### gRPC TimeService Documentation

## Introduction
The gRPC TimeService is a service designed to provide time-related functionalities over a secure channel. Leveraging the gRPC framework, this service allows clients to retrieve the current UTC time and query a file-based time database securely. In this documentation, we'll explore the properties and methods of the TimeService, focusing on its usage and security features.

## Properties
### Logger

`private readonly ILogger<TimeService> _logger;`

The _logger property is an essential component of the TimeService, providing logging capabilities to record messages and events throughout its execution.

## File and Path Properties

`private string _file;
private string _desktopPath;
private string _filePath;`


These properties are key to the file-based database system used by the TimeService. _file denotes the name of the file, _desktopPath represents the path to the desktop, and _filePath combines these two to specify the full file path.

## Public Methods
### GetCurrentTime

`public override Task<TimeResponse> GetCurrentTime(TimeRequest request, ServerCallContext context)`

This method is the gateway to retrieving the current UTC time. It not only fulfills this immediate request but also logs the time into a secure file database, ensuring a record of each request. The logged time is then encapsulated in the TimeResponse message for the client.

## QueryTimeDatabase
`[RequireHttps]
public override Task<QueryResponse> QueryTimeDatabase(Certificate certificate, ServerCallContext context)`

This method exemplifies this security commitment by enforcing communication over HTTPS through the [RequireHttps] attribute. It allows clients to query the time database, returning a QueryResponse containing a list of time logs.


## Private Methods
### LogTimeInFileDB

`private void LogTimeInFileDB(string currentTime)`

Handling the file-based database, this method logs the provided time information securely. It checks for the existence of the file, creating it if necessary, or appending the time information if the file already exists.


### GetTimeLogs

`private List<string> GetTimeLogs()`

For querying the time database, this method retrieves time logs from the file. It gracefully handles scenarios where the file does not exist, logging a critical message and returning an empty list.

## Conclusion
The gRPC TimeService offers a secure and efficient means of managing time-related information. By combining gRPC's capabilities with HTTPS enforcement and a file-based database system, this service is well-equipped to meet the demands of secure applications.

# Note
The server is allowing for a custom certificate.

....
`// Get the path to the desktop
    string desktopPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);

    // Combine the desktop path with the file name
    string filePath = Path.Combine(desktopPath, file);

    if (File.Exists(filePath))
    {
        // Load the certificate
        var cert = new X509Certificate2(filePath, password);`
...

This will check if you have a file under the desktop and it will load the certificate.
