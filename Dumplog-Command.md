## Description
The DUMPLOG command is sent from a client to the transaction server. The transaction server must return an XML file of all logging activity.

### Problem (Milestone 1)
The DUMPLOG command involves returning an XML formatted file based on a DUMPLOG command plus a filename parameter from the client side. How might the transaction server handle such a request?

### Considerations
The logging data is stored server side, and must be sent to the client at any time.
The data can be pre-formatted and sent to the client, but this takes up valuable server processing time, but removes the need to utilize client processing power for potentially large datasets.
The data can be sent as raw tree-object data (as JSON, or raw bytes) to the client, but this leaves the client to do the processing.

### Possible Solutions 
Server side log processing.
Client side processing.
Dedicated server to handle log requests.

### Solution
For the sake of time, for Mileston1 it was decided to let the TransactionServer handle XML log processing.