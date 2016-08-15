In FPC naming has no official format between the Client and Agent but using unsigned 32 bit integers MUST be support.  Other formats such as strings or URIs MAY be supported.  The only requirement is that all names used to identify entities must be unique at the Client/Agent pair for each entity type, e.g. Context, Port, etc.  This is done by using binary comparison of names at the Agent. If a creation attempt occurs for an entity where the name already exists a NAME_ALREADY_EXISTS error is raised.

# Scope Support
The Optional BaseName Registry support feature is provided to permit Clients with common scopes, referred to in this specification as BaseNames, to track the state of provisioned Policy Information on an Agent.   The registry records the BaseName and Checkpoint set by a Client.  If a new Client attaches to the Agent it can query the Registry to determine the amount of work that must be executed to configure the Agent to a BaseName / Checkpoint revision.  A State value is also provided in the registry to help Clients coordinate work on common BaseNames.



