Welcome to the Data Life Tracker wiki!

# What is Data Life Tracking?

There is a class of application that has, at its core, a number of similarities to many other applications. Simply by thinking a little bit about what the application does, you can condense it down to a core service. This project covers applications that track data state changes through a lifecycle.

## What Do You Mean by Data Lifecycle?

If you think about a ticketing system for a customer support center you can see that the data – the ticket that represents the customer's request for service – has a life. Here is a simple example.

Creation -> Assignment -> Work In Progress -> Resolution -> Closure

**Creation** is the step in which the data is created. Some of the fields will be known, while others will be discovered later.

**Assignment** is the step in which the ticket is assigned to a person for work. The actual assignment of a person is a state change, which comes with additional fields of data being associated with the ticket. Information on the state change – what the name of the new state is, who made the change, when the change was made, etc. – will also be captured and associated with the ticket.

**Work In Progress** is the step where the assigned person acknowledges that they have accepted the assignment and have started working on the ticket. Once work is in progress rules may apply, such as requirements to update the progress of the work, parts and services ordered, etc.

**Resolution** is the step where the assigned person indicates that the request is complete. Again, not only will the state of the data reflection the resolution, but additional data has likely been collected and added to the record.

**Closure** is the final step where the request is complete. This generally includes either the requested explicit agreement that all work is complete, or generally that no complaint has been registered within a period of time, indicating implied agreement.

This is just one example. Each application that fits this pattern will have variations. For example a bug tracker has record-oriented data, state as it transitions from bug discovery to release of a solution, and a lifecycle in which data accumulates over time to reflect work performed. What differs might be that the reporter of the bug is not the person that determines closure is met, or that there might be multiple people assigned (developer, QA tester, deployer, etc.).

Once you have the core functionality built, you can modify it to suit the needs of your project.

# What is the Data Life Tracker?

Data Life Tracker is an application that provides the server-side functions to create, read, update, and delete record-oriented data that is modified as the data moves from state-to-state. The application is run in a serverless architecture (AWS) and accessed using a REST API.

What is not covered by this project is the client side. Implementers can develop any client-side application they wish, using any technology they desire, as long as they can communicate requests to Data Life Tracker through its REST API.

# What are the Components Used?

The main entrypoint for client applications is the AWS API Gateway. It will handle all REST API calls and route them to the appropriate handlers, which will be written as AWS Lambda functions using NodeJS. These handlers will in turn access any storage required (AWS S3), along with any database access (AWS DynamoDB).