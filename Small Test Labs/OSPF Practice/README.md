- Instead of manually going into each interfaces on a router to assign them with *ip ospf 1 area 0*
    - I can go into global conf mode, hit *router ospf 1* and then configure the network ip address and wildcard mask that matches the local interfaces.
    - For example: R3 has gi0/0/0 with 192.168.10.0/29 network and gi0/0/1 with 192.168.0.0/29
    - You would configure *network 192.168.10.0 0.0.0.7 area 0* for gi0/0/0 and *network 192.168.0.0 0.0.0.7 area 0* for gi0/0/1.

[Todo]
    - Add OSPF network on loopback of R1, R2, and R4 onwards. R3 is already added.
    - Check why R4 to R5 is always preferred instead of going into R6 when the path is destined for R7.