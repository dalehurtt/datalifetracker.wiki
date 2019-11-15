Welcome to the Data Life Tracker wiki!

# What is the Data Life Tracker?

There is a class of application that has, at its core, a number of similarities to many other applications. Simply by thinking a little bit about what the application does, you can condense it down to a core service. This project covers applications that track data state changes through a lifecycle.

## What do you Mean by Data Lifecycle?

If you think about a ticketing system for a customer support center you can see that the data - the ticket that represents the customer's request for service - has a life. Here is a simple example.

Creation -> Assignment -> Work In Progress -> Resolution -> Closure

**Creation** is the step in which the data is created. Some of the fields will be known, while others will be discovered later.

**Assignment** is the step in which the ticket is assigned to a person for work. The actual assignment of a person is a state change, which comes with additional fields of data being associated with the ticket. Information on the state change - what the name of the new state is, who made the change, when the change was made, etc. - will also be captured and associated with the ticket.

**Work In Progress** is the step where the assigned person acknowledges that they have accepted the assignment and have started working on the ticket. Once work is in progress rules may apply, such as updates on progress to the work, parts and services ordered, etc.


