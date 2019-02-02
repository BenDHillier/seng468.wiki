## Description
The design decisions for rapid prototyping a working solution for the February 1st Milestone.

![](https://github.com/BenDHillier/seng468/blob/master/phase1_architecture.png)

### Problem
What language and/or framework will be the best fit for this type of prototype, and potentially the final product?

### Considerations:
A language and framework familiar to all members of the design team so that the learning curve does not eat up valuable development time.
A framework which lends itself to rapid prototyping, doing a lot of heavy lifting in the background so that developers on this project aren't continuously "re-inventing the wheel".
A framework based on the REST API that can also be deployed into a container for later scalability.
Active developer community with extensive documentation.

### Possible Solutions:
NodeJS (Javascript)
SpringBoot (Java)

### Solution:
It was decided that SpringBoot would be used since this framework was familiar to 2/3 team members, but Java was familiar to all three team members.
SpringBoot is a Maven/Gradle based web application development framework which utilizes annotations to accelerate creation of well-known web application solution conventions.
SpringBoot works with Docker.

### Problem
What components of the software architecture will be present at this milestone?

### Considerations:
To what extent is the solution at this milestone required to mirror the based architecture of the final solution?
Is a Web Server between the Client Server and Transaction Server required at this milestone for only one user?

### Possible Solutions:
Build all components (Client, Web Server, Transaction Server, Load balancer, Database server, Cache, etc)
Build only those components necessary to handle one user (Workload generation simulated client, Transaction Server, Database).

### Solution:
It was decided for the sake of time that only a barebones solution would be implemented to meet the first mileston requirements.