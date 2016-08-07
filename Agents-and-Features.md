# Overview
An FPC Agent may be co-located and solely dedicated to a single DPN and referred to as a basic agent. When it serves many of them it is referred to as a multi-dpn agent. 

A basic agent will expose supported dpn-groups and the identifier and control proptocol of the DPN it supports.  

The multi-dpn agent exposes a list of the dpns it supports.  This data includes the DPN's associated control protocols, DPN group participation, ip address and identifier.

Multi-dpn agents may also support client and auto binding.  Client binding agents support bind-dpn and unbind-dpn operations that associate a DPN ID with the uri of a topology entity present on the agent.  The Agent then takes the appropriate measures to prepare the new DPN for supporting FPC based instructions sent from the Client to the Agent.   An auto-binding Agent will based upon internal mechanisms bind a topology entity as a DPN.  When bound, the agent will send out a notification to all subscribed Clients.

