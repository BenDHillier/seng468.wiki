## Description
when user sends a BUY, we need to give them the quote for the specified stock symbol, and then every 60 seconds that they do not COMMIT or CANCEL the BUY we need to give them a new quote. 

### Problem
Can’t send the multiple quote responses through a normal connection.
### Considerations:
- Accuracy: how close to 60 sec will it be

- Race Condition: User sends buy commit/cancel just before 60 seconds is up but doesn’t reach db before the quote expires

- Client Side: Ideally this solution should not depend on the web client doing anything. In fact since this is a business requirement, and we want all business logic in the transaction server, this should all be done using the transaction server.

- Accurate Quote: Since the COMMIT BUY command only takes the userid and automatically selects the most recently executed buy, we need to take great care to ensure the user is provided with the correct quote for what they will be buying.

### Possible Solutions:
- WebSockets: Open up a websocket that will respond with new quotes every sixty seconds. Will likely want to cancel the buy if user disconnects from socket (I believe the prof said if user disconnects it is ok to cancel the buy but we may want to double check that). This will place a heavier load on the server since a connection must be kept open until the buy has been completed.

- Multiple requests: After receiving a buy response, client waits 60 sec and then sends a new buy request. Less heavy load on the server, but may not work properly with the workload file, and client would contain business logic which is not ideal.

- Hybrid (Current preferred solution): Client has socket connection to web server. Web server does multiple requests to transaction server. Less load on the transaction server, keeps business logic out of web client, and should (probably) still work with the workload files. 

- Server auto-updates: Server creates thread that waits 60 seconds before getting new quote which is written to db. Web client automatically sends a request every 60 seconds to look at what the new quote is.

### Problem: 
Recognize a buy as expired and/or removing expired buys from BuyRepo

### Possible Solution:
- When creating a buy, set up a db trigger to auto-remove the entry after 60 sec. 
  - Is this possible?
  - Don't really like the idea of business requirements being in the db. Ex. if the 60 sec changed to 90 seconds, we'd have to change it in the codebase as well as the DB (which could possibly get missed and be hard to debug).
- Use the buy entries timestamp to determine if expired. 
  - Could possibly remove expired entries when you notice them, but it’ll likely still leave a lot of expired entries which could fill up the db over time.
  - Transaction server could handle the deletion by creating a thread for deleting the entry immediately after entry creation (could tie into re-quote requirement).

