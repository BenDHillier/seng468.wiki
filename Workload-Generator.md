## Description
A command line based script which simulates potentially many clients sending many requests in rapid succession.

### Problem
For a relatively large-scale software system such as this, it's necessary to simulate multiple simultaneous users sending commands to the software. This is important to rest robustness of the system, and to determine how to scale up the project as client requests become more voluminous.

### Considerations:
How fast can a simulated client send command requests to the solution software?
Is it necessary for a simulated client to wait for a reply from the server before sending another request?
Should workload generation be done by multiple clients running different scripts from different machines?
Is it enough to simulate workload by rapidly sending commands to a server from one script, one IP and one port?
How should positive replies from the server be handled?
How should negative replies from the server be handled?

### Possible Solutions:
Shell script based client sending rapid CURL commands to simulate the workload.
Java based client to read in a workload-generation file and make client requests.
Python based client to read in a workload-generation file and make client requests.

### Solution:
A Python based client simulations script was decided upon. The primary reasons were simplicity in parsing out an input file. In addition, the httplib, urllib, and urllib2 libraries in Python2 make sending REST based commands to a listening server much easier than those used in Java. Moreover, the REST commands in the urllib and httplib libraries are blocking requests; that is, execution of the client-script is paused until a reply is received from the server.<p>

It was decided that Shell wouldn't be used just due to extensibility considerations. Future shell script solutions for more than just one user may become a lot more complex very quickly.