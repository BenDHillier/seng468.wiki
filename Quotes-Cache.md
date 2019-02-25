## Option 1: Redis Server

### Pros:
- A team member has experience with this technology
- It will fit nicer into our current implementation

### Cons:
- Cache misses will likely be slower due to having three outgoing calls 
(Check Redis and miss, Call Quote Server, Store quote in Redis)
- Non-centralized calls to quote server could be more complicated
- Non-centralized thread pooling of Quote server connections

## Option 2: Lightweight Java Server using Google Guava Cache

### Pros:
- Centralized calls to quote server
- Centralized thread pooling 
- Only two outgoing calls for cache miss 
(Transaction server calls Cache server, Cache server calls Quote server)
- With Google Guava, just pass a function during Cache construction to instruct what to do for cache miss

### Cons:
- More setup then a Redis server
- More code to change and move around 

## Decision:

We opted to create a Redis Server because we believe it will be faster to implement and should have satisfactory performance. After implementing the Redis Server we will conduct performance tests to determine if it satisfies our performance needs.