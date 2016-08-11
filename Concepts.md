# Policy Related Concepts

* Actions - A specific treatment applied to a packet.  Actions are assigned an identifier and contain a type and value.

* Descriptor - An entity that describes a filter for a packet.  If the packet matches (passes) the filter it is said to be consumed by or taken by the Descriptor.  Many specifications also used the terms Filter, Traffic Descriptor or Traffic Selector (a term used in RFC 6088).  A packet that meets the criteria of a Descriptor is said to _satisfy_, _pass_ or _is consumed by_ the Descriptor.  Descriptors  are assigned an identifier and contain a type and value. 

* Rules - A structure that has a Collection of Descriptors and Actions.  All Descriptors MUST be satisfied before the Actions are taken.  This is known as an _AND_ Descriptor list, i.e. Descriptor 1 AND Descriptor 2 AND ... Descriptor X MUST be satisfied for the rule to apply.  These are an internal to the Policy, i.e. it is not a first class, visible object at the top level of an agent.  Each Action and Descriptor are given Identifiers to assist in deleting individual list members of the Rule.  Every Action also comes with an order value that specifies the execution order of Actions and simplifies DPN processing.  A Rule references the Descriptors and Actions by their Identifiers and does not directly contain Action and Descriptor structures.

* Policies - These are a collection of Rules.  Each Policy has a Policy Identifier and a List of Rules/Order pairs. Unlike the AND filter matching the Policy uses and OR matching to find the first Rule whose Descriptors are satisfied by the packet.  The search for a Rule to apply to packet is executed according to the Order values of the Rules.   This is an ascending order search, i.e. the Rule with the lowest Order value is tested first and if its Descriptors are not satisfied by the packet the Rule with the next lowest Order value is tested.  Policies contain Rules as opposed to references to Rules.

* Policy Groups - This is an aggregation of Policies and provides a convenience mechanism for aggregation.  Common applications include aggregating Policies that are defined by different functions, e.g. Network Address Translation, Security, etc.  The structure has an Identifier and references the Policies via their Identifiers.   

# Ports and Contexts

* Ports - Ports contain Policy Groups (via reference to their Policy Group Identifiers) and have an Identifier.  They may be instantiated on the DPN at the discretion of the Agent.  Being Policy based and having the ability to specify Rules with Forwarding related Actions, Ports can take on functions such as Network Address Translation, Routing, etc.  

* Contexts - Contexts provide Port functionality with a focus on hierarchically related forwarding functions such as Mobility.  They have attributes such as uplink/downlink Quality of Service (QoS) and tunnel and assigned IP, e.g. delegating prefixes, as well as the ability to reference parent Contexts.  When a parent Context is reference the descendant, e.g. child, can inherit required properties and policies.  Contexts have fate sharing - when a Context is deleted all of its descendants are deleted.  They are also assigned Data Plane Nodes (DPNs).

Although Contexts are hierarchical Ports are not.  There are distinct advantages in Contexts for the hierarchical representation including limiting the amount of over the wire information transported and fate sharing during deletion.  However, Client MUST avoid creating deep, arbitrary hierarchies as this creates major disadvantages.   A two tier hierarchy is common in many mobility solutions but further depths SHOULD be avoided.

# Data Plane Nodes (Topology)

Data Plane Nodes may be organized into _Data Plane Groups_.  A Context is attached to a DPN Group indirectly (by reference to the DPN Group Identifier) or directly through specification of the structure in the Context.

A DPN specifies the connectivity information for the Agent, supported Control Protocols and the DPN Groups it is a part of. 

DPN Groups specify the Mobility Role, supported access technologies and mobility profiles.  It also specifies connected peer groups.
