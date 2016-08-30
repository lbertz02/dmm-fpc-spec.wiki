Two RPCs are provided for provisioning:
* Configure (CONF) - takes a single operation 
* Configure-bundles (CONF_BUNDLES) - takes multiple operations that are to be executed as a group with partial failures allowed. They are given an execution order.

# Header
Each operation contains a header with the following data:
* CLIENT_ID - FPC Identity - FPC Client Identifier
* DELAY - Unsigned 32 - Delay in milliseconds from the time received for the operation to take effect
* SESSION_STATE - Enumeration - Sets the expected state of the Session (entities embedded in the Operation) after successful completion of the operation.  This can be 'complete', 'incomplete' or 'outdated'.   Any operation that is 'incomplete' MAY NOT result in communication between the Agent and DPN.  If the result is 'outdated' any new operations on these entities or new references to these entities have unpredictable results.
* ADMIN_STATUS - Sets the administrative status for all entities.  If the status is set to virtual any existing data on the DPN is removed.  If the value is set to disabled then an operation will occur on the DPN IF the entity exists on the DPN.  If set to 'active' the DPN will be provisioned.
* OP_TYPE - Create, Update, Query or Delete.
* COMMAND_SET - An optional bitset noting the desired, technology specific requests to process.  
* Operation Input (See below)

# Operation Input
Operation Input contains the following information:
* OP_ID - Unsigned 64 - Operation Identifier
* Clone Instructions, if the feature is supported (see below)
* Descriptors
* Actions
* Policies
* Policy-Groups with Optional COMMAND_SET
* Ports with Optional COMMAND_SET
* Contexts with Optional COMMAND_SET

When CONF is invoked only a single op-input value is provided with the header.  A CONF_BUNDLES request will contain multiple inputs with unique ID values along with the header.

# Configure Result Values (CONFIG_RESULT)
Results will be supplied per operation input. Each result contains the RESULT_STATUS and OP_ID that it corresponds to.  RESULT_STATUS may be:
* OK - SUCCESS
* ERR - An Error has occurred
* OK_NOTIFY_FOLLOWS - The Operation has been accepted by the Agent but further processing is required.  A CONFIG_RESULT_NOTIFY will be sent once the processing has succeeded or failed.

If the operation is successful, the result MAY contain nothing or a entities created as part of the operation. This includes optional lists of the following entities:
* Descriptors
* Actions
* Policies
* Policy-Groups
* Ports
* Contexts 

If an error occurs the following information is returned.
* ERROR_TYPE_ID (Unsigned 32) - The identifier of a specific error type
* ERROR_INFORMATION - An OPTIONAL string of no more than 1024 characters. 

# Configuration Result Notification
A CONFIG_RESULT_NOTIFY occurs after the Agent has completed processing related to a CONFIG or CONFIG_BUNDLES request.   It is an asynchronous communication from the Agent to the Client.

The value includes the following data:
NOTIFICATION_ID - An unsigned 32 integer for the notification.
TIMESTAMP - An unsigned 32 integer representing the time that the notification originated from the Agent.
A list of one or more CONFIG_RESULTS

# Cloning
Cloning is an optional feature that allows a Client to copy one structure to another in an operation.  Cloning is always done first within the operation (see Operation Order of Execution for more detail).  If a Client wants to build an object then Clone it using CONFIG_BUNDLES with the first operation being the entities to be copied and a second operation with the Cloning instructions. A CLONE operation takes two arguments, the first is the name of the target to clone and the second is the name of the newly created entity.  

# COMMAND_SET
The COMMAND_SET is a technology specific bitset that allows for a single entity to be sent in an operation with the requested sub-transactions to be completed.  For example, a Context could have the Home Network Prefix absent but it is unclear if the Client would like the address to be assigned by the Agent or if this is an error.  Rather than creating a specific command for assigning the IP a bit position in a COMMAND_SET is reserved for Agent based IP assignment.  Alternatively, an entity could be sent in an update operation that would be considered incomplete, e.g. missing some required data in for the entity, but has sufficient data to complete the instructions provided in the COMMAND_SET.

# Agent's Operation Processing Order
## General Order
The Agent will process entities provided in an operation in the following order:
* Clone Instructions, if the feature is supported
* Descriptors
* Actions
* Policies 
* Policy-Groups according to COMMAND_SET order processing 
* Ports according to COMMAND_SET order processing
* Contexts according to COMMAND_SET order processing

## Command Set Order Processing
The following Order Processing occurs when COMMAND Sets are present
1. The Entity specific COMMAND_SET is processed according to its bit order unless otherwise specified by the technology specific COMMAND_SET.
2. Operation specific COMMAND_SET is processed upon all applicable entities (even if they had Entity specific COMMAND_SET values present) according to its bit order unless otherwise specified by the technology specific COMMAND_SET.
3. Operation OP_TYPE is processed for all entities.

## Operation Reference Scopes (Optional)
The Operations Reference Scope is an optional feature that provides the scope of references used in an operation.  They are
1. op - All references are contained in the operation body (intra-op)
2. bundle - All references in exist in bundle (inter-operation/intra-bundle). NOTE - If this value comes in CONFIG call it is equivalent to 'op'.
3. storage - One or more references exist outside of the operation and bundle. A lookup to a cache / storage is required.
4. unknown - the location of the references are unknown.  This is treated as a 'storage' type.

An agent that only accepts 'op' or 'bundle' reference scope messages is referred to as 'stateless' as it has no direct memory of references outside messages themselves.   This permits low memory footprint Agents.  Even when an Agent supports all message types an 'op' or 'bundle' scoped message can be processed quickly by the Agent as it does not require storage access. 