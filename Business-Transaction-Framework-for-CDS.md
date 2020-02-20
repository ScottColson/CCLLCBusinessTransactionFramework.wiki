The Business Transaction Framework for CDS (BTF for short) is starting point to build complex business processes on top of the Microsoft PowerApps and the CDS platform. 

Several years ago I was fortunate to get hired on as the CRM Architect for a complex Dynamics 365 CRM implementation that would be used by a Department of Motor Vehicles to issue and manage drivers licenses and vehicle registrations. This project is based on rethinking some aspects of that system to make it more generic and more extensible. I've created this as a starting point for what I hope will be my next project. 

### Architectural Frame

This framework consists of the following modules that provide layers of functionality that stack to provide an overall framework that can be used to create business specific solutions:

- The **Platform Module** provides code interfaces and related data structures to manage users, channels, roles etc. as well as some key components that support deferred implementation of coded components that rely on meta data stored in the BTF system.

- The **Revenue Module** provides the functionality and data storage related to tracking revenue generation including defining fees, capturing payment, and providing a journal of financial activity in the system. 

- The **Documents Module** contains functionality to create, capture, and store documents in the system. These are documents specific to a business process and by no means in the functionality intended to replace a document management system.

- The **Process Module** provides the functionality to define and carry out a process to complete a transaction (aka a unit of work) in the system. Processes provide execute a combination of steps that include user interaction and data capture, conditional branching and various function specific tasks. The most important part about these steps is that they are extensible.

Within each of these modules the architecture is further broken up into the following slices:

- Business logic code that implements the core functions of the system independent of the CDS platform. This results in a better overall design that allows portability to other data platforms as well as the ability to implement on a different set of CDS entities if required.

- Data layer code that allows the business logic to access the CDS data.

- CDS Plugins that allow CDS Actions to initiate Business Logic.

- CDS Solutions that combine Plugins, CDS Actions, CDS Entities and supporting web resources into a deployable managed solution.
 



