The Business Transaction Framework for CDS (BTF for short) is starting point to build complex business processes on top of the Microsoft PowerApps and the CDS platform. 

Several years ago I was fortunate to get hired as the CRM Architect for a complex Dynamics 365 CRM implementation that would be used by a Department of Motor Vehicles to issue and manage drivers licenses and vehicle registrations. This project is based on rethinking some aspects of that system to make it more generic and more extensible. I've created this as a starting point for what I hope will be my next project. 

### Key Concepts

**Business Transactions**. A unit of work completed by an Agent on behalf of a customer. Business transactions have the following characteristics:

* A definite beginning and end state. 
* A customer that receives the benefit of completing the transaction.
* A starting context based on what existing record the transaction started from.
* A defined process consisting of multiple steps that move the transaction from the beginning to the end.
* Requirements that must be met to complete the transaction. Requirements are automatically evaluated as part of completing the process and can optionally block progress within the process until a requirement is met.
* Fees that must be paid by the customer to complete the transaction.
* A data capture record linked to the transaction that is used to capture process specific data and provide the user experience.

**Deferred Implementation**. Deferred Implementation provides a way to create coded implementations to complete an operation that depend on meta data stored in BTF entities to execute. This model allows developers to code extensions to the BTF that can be used by process creators creating processes in the BTF. It analogous to creating Connectors for the PowerAutomate platform, however, deferred implementation components in the BTF operate synchronously within the sandboxed plugin process space. Deferred Implementation is used to implement Logic Evaluators and Process Steps in the BTF.

**Logic Evaluators**. Logic evaluators are used to interact with the CDS system or other systems used by the overall system to make simple true/false decisions that are used to validate requirements or select conditional branches within a process. Evaluators use a deferred implementation model where metadata stored in the BTF _Evaluator Type_ entity is used to identify and activate code to complete the operation. The BTF includes implementations for the following evaluation types based on common CDS abilities but developers can create logic that interacts CDS in other ways or with external systems to make decisions:

* Data Record Query Match - executes a defined FetchXml query against the data capture entity type and validates that the current data capture record would be found with that query. This provides a generic way of testing field values of the data capture record or the related customer. It also makes it possible to test for the existence of records of a certain type related to the customer.

* Data Record Action - this evaluator type executes a CDS Action process bound to the data capture entity where the Action returns a Boolean value. Since a CDS Action can do almost anything, this particular evaluator type can cover many situations.

### Deployment Modules

The system consists of the following modules that provide layers of functionality that stack to provide an overall framework that can be used to create business specific solutions:

- The **Platform Module** provides code interfaces and related data structures to manage users, channels, roles etc. as well as some key components that support deferred implementation of coded components that rely on meta data stored in the BTF system.

- The **Revenue Module** provides the functionality and data storage related to tracking revenue generation including defining fees, capturing payment, and providing a journal of financial activity in the system. 

- The **Documents Module** contains functionality to create, capture, and store documents in the system. These are documents specific to a business process and by no means in the functionality intended to replace a document management system.

- The **Process Module** provides the functionality to define and carry out a process to complete a transaction (aka a unit of work) in the system. Processes provide execute a combination of steps that include user interaction and data capture, conditional branching and various function specific tasks. The most important part about these steps is that they are extensible.

Within each of these modules the architecture is further broken up into the following slices:

- Business logic code that implements the core functions of the system independent of the CDS platform. This results in a better overall design that allows portability to other data platforms as well as the ability to implement on a different set of CDS entities if required.

- Data layer code that allows the business logic to access the CDS data.

- CDS Plugins that allow CDS Actions to initiate Business Logic.

- CDS Solutions that combine Plugins, CDS Actions, CDS Entities and supporting web resources into a deployable managed solution.
 



