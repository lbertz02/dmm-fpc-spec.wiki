Two RPCs are provided for provisioning:
* configure - takes a single operation 
* configure-bundle - takes multiple operations that are to be executed as a group with partial failures allowed. They are given an execution order.

Each operation contains a header with the following data:
* Client ID - FPC Identity - FPC Client Identifier
* Delay - Unsigned 32 - Delay in milliseconds from the time received for the operation to take effect
* Session State - Enumeration - Sets the expected state of the Session (entities embedded in the Operation) after successful completion of the operation.  This can be 'complete', 'incomplete' or 'outdated'.   Any operation that is 'incomplete' MAY NOT result in communication between the Agent and DPN.  If the result is 'outdated' any new operations on these entities or new references to these entities have unpredictable results.
* Administrative Status - Sets the administrative status for all entities.  If the status is set to virtual any existing data on the DPN is removed.  If the value is set to disabled then an operation will occur on the DPN IF the entity exists on the DPN.  If set to 'active' the DPN will be provisioned.
* Operation-Type - Create, Update, Put, Query or Delete.
* Command-Set - An optional bitset noting the desired, technology specific requests to process.  

Operation Input contains the following information:
* ID - Unsigned 64 - Operation Identifier
* Clones or Cloning Instructions, if the feature is supported (see below)
* Descriptors
* Actions
* Policies
* Policy-Groups
* Ports
* Contexts

When CONF is invoked only a single op-input value is provided with the header.  A CONF_BUNDLE request will contain multiple inputs with unique ID values along with the header.

Results will be supplied per operation input.  Each result MAY contain:
* result - One of 3 values - ok, err (error) or ok-notify-follows which indicates the message was received and an asynchronous notification will be returned regarding the final result.
* error-type - The identity of a specific error type
* error-information

When responding to a CONF_BUNDLE the result will also include a list of operation results with the Operation ID the result applies to. 
