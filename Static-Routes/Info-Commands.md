**Procedures/Commands**
- ``show ip protocol`` will show the following:
     - Routing protocols runnnig
     - Virtual instance name
     - Autonomous system (AS)#
     - Networks participating
     - K-value metrics
     - Prefix/filter lists
     - Summarization
     - Max equal cost load sharing paths
     - Administrative Distances (AD)

- Static Routes:

     - Use ``ip route 0.0.0.0 0.0.0.0 10.20.40.254 name default_out`` for Next-Hop/recursive route
     - Use ``ip route 0.0.0.0 0.0.0.0 G0/0 10 name default_route`` for directly connected
     - Use ``ip route 0.0.0.0 0.0.0.0 G0/3 dhcp`` for interface with dhcp IP
     - Use ``ip route 0.0.0.0 0.0.0.0 S0/0/1 190 name Alt_Default_to_HQ`` for floating (used with SLA)