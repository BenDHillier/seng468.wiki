## Description
All activity must be logged on the system, stored, and accessed in XML format when requested by a client.

### Problem (Milestone 1) 
There are many log entries to generate based on client commands that, individually, can generate a cascade of potential entries. Once we start to process commands back to back, logging will become computationally very expensive. Not only that, but how do we wish to store the logs? The ability to log efficiently is essential for this project if we want to see a high number of transactions per second once we begin to scale up.

### Considerations
Storage location.
Format of stored log data.
Retrieval of stored log data.
Processing of stored log data.
Available logging frameworks vs custom logging services.

### Possible Solutions 
In combination with either: 1) utilize existing logging frameworks such as log4j or logback, or 2) creating a custom logging service taking advantage of interfaces and dependency injection, we store all log entries in one large database table, or separate tables.

### Solution
For the purposes of Milestone 1, it was decided to store log entries in individual tables. For example, tables user_command_logs, account_transaction_logs, error_event_logs, etc. would exist. When the Transaction Server receives a "DUMPLOG" command, then the server would query all log tables, placing them into Java tree-objects, and convert those objects into XML using existing XML frameworks. The generated data would be returned to the client as a file.

In addition, and for the sake of simplicity, a customized logging service class was created for this milestone. While more cumbersome to make work in the code than a simple logging framework, the setup of this solution was faster than figuring out how to set up and customize an enterprise focused solution such as Log4J or Logback.