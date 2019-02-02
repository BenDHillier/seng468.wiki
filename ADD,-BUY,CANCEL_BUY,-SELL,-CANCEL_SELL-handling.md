## Description
How the team decided to handle implementation of the **ADD, BUY,CANCEL_BUY, SELL, CANCEL_SELL** commands sent from client side for Milestone 1 requirements.

### Problem (Milestone 1) 
Based on a REST style **ADD, BUY,CANCEL_BUY, SELL, CANCEL_SELL** command sent from a client, how will the **ADD, BUY,CANCEL_BUY, SELL, CANCEL_SELL** commands be handled and processed on the transaction server?

### Considerations
For the **1userWorkloadGeneration.txt** file there are quite a number of commands to process. However, there aren't so many commands that a Web Server is required to handle processing commands from many users. There is only 1 user to worry about with a relatively few number of commands.

### Possible Solutions 
1. Create one client generator, one web service, one transaction server, one database, and a mock quote server.
2. Create only the architecture components necessary to carry out handling of 1-user-workload generation.

### Solution
The decision to have only a barebones architecture was made later in the milestone due to mounting development backlogs. The **ADD, BUY,CANCEL_BUY, SELL, CANCEL_SELL** commands would be sent directly to the Transaction Server instead of through a Web Server client handler. Neither the Web Server nor a load balancer was required for this phase of the project.