### High Availability of Relay Server
High Availability of Relay Server with the following approach:

**Two or more Relay Servers read from the Source Data Source**

Two or more Relay Servers read from the Source Data Source. The clients connect to Relay Servers via a HTTP LB. Since the requests from clients are over HTTP one of the Relay Servers or both serve the request based on the configuration in the LB. When one Relay goes down the other handles the requests.  
