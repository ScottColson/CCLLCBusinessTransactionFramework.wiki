The Platform module provides underlying scaffolding for building out processes

Customers generally reflect the recipient of the end product of a BTF process. Within the framework of this implementation they are represented by either Account or Contact records.

Record Classes are used to identify any group of customers that might require special handling or restricted access depending on the nature of the implementing agency.

Agents in the BTF represent the person that is interacting with the system to produce a result. Depending on the Channel, the Agent might be a System User, a Partner Worker, or a Customer. Agents that are interacting with the system via a Customer facing channel can only act behalf of specifically assigned customers which would generally be themselves but could might also include a wider range of customers based on family or guardianship conditions. Agents might also be specifically precluded from acting on business processes affecting one or more individual customers or entire classes of customers.

Roles are assigned to Agents to identify process specific permissions within the BTF that are granted to an agent. These roles are independent of security roles that control data access. 

System Users represent internal system users that directly access the system as Agents.

Partner Workers represent individuals that work within a Partner organization. Depending on the implementation and associated licensing, these workers may access the system directly or they may use some form of partner facing portal or application. 

Partners represent the organizations outside of the primary agency that use the system to complete work on behalf of the primary agency.

Location represents a physical location, office, etc. to provide logging of where a process was started as well as where individual steps of the process where completed. Locations also provide logical grouping for Devices.

Devices represent specific equipment used by the BTF to complete the process. Devices include things like workstations, scanners, printers, and cameras that the BTF has access to and might control.

Channels identify various avenues of access to the BTF system. Channels can either be direct access through a CDS application or some form of secondary access such as a partner or customer facing portal or application that does not rely on the hosting CDS system.

Data-Of-Record is a broad classification of record types in the system that are considered part of a customer's overall data set in the system. Generally speaking Data-Of-Record is an output of a BTF process. Depending on the function of the implementing agency this could be anything from equipment warranties to drivers licenses.

Transactions for the hub of any process built in the BTF. More detail about the function of transactions is available in the [[CCLLC.BTF.Process]] section.

WorkSessions are used to collect information about an Agents current session in the system and also control the ability to initiate new processes for a customer based on the Agents assigned roles as well as any limits applied to the Agent regarding particular Customers or Customer Classes.

Logic Evaluators are a class of components created to run in the BTF that use data directly or indirectly available to a BTF process to make a logical decision. These evaluators are examples of a deferred implementation component that relies on activation of a code class by name using .NET Reflection. The platform module provides a means to store meta data about specific evaluator types as well as the ability to activate one of these evaluators when needed. 



The Platform module provides the necessary code base to support deferred implementation. This code base includes the following components:

- The Deferred Implementation interface used to facilitate the activation of any deferred implementation component.

- A Deferred Activator interface and concrete implementation that uses .NET Reflection to find and then activate a particular class within an assembly. Because the deferred activator is used within a CDS plugin, the assembly is either the assembly that contains the plugin code or an assembly that has been merged into the CDS plugin assembly using ILMerge.

- The SerializedParameters interface that facilitates passing coded parameters in through an CDS entity that stores the metadata of a deferred implementation component. 

- A ParameterSerializer interface and concrete implementation based on the System.Runtime.Serialization.JSON module to manage simple JSON dictionary objects.












