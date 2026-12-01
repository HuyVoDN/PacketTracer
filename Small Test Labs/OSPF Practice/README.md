### Path Cost, Out-going Interfaces
- Cost Equation = Reference Bandwidth / Interface Bandwidth
    - Default value of Reference bandwidth is always 100Mbps (FastEthernet).
    - **Remember to change your reference bandwidth to match Gigabit speed over FE so paths are correctly chosen**.

- Path selections from cost changing will be determined by the **OUTGOING** interface.
    - For example, if you want the path going into R7 to choose R3 to R4, R5 route. 
        - Changing R6 Gi0/0/0 bandwidth/cost will not affect the path selection
        - You should instead, modify Gi0/0/1 of R6. Lower the bandwidth.
        - The same applies backwards, if you want traffic going from R7 to R3 to be through R4, R5 instead of R6? Modify Gi0/0/0.
        ![Outgoing Interface](images/R6_conf.png)
        
### BR, DBR and Drother

- In this example, since R7 has the highest ip address (192.168.1.7) between R5, R6 and R7 itself, that makes it the DR for the network at 192.168.30.0/28
    ![BR and DBR](images/R7_BR_DBR.png)
- However, at 192.168.40.0/28, R9 is the highest one, then R8 is the second highest, thus R7 is Drother.

### OSPF Neighboring States: How routers go from unknown to fully form adjacency
- A screenshot of the processes: ![OSPF Neighboring](images/OSPF_NeighborStates.png)
- The process follows these states:
  - ***Down***: nothing yet.
  - ***Init***: Current router receives a hello packet from neighboring router containing its routerID.
  - ***2 Way***: Both routers see their own routerID in each other's Hello packets. Now that bi-directional comms has been established, **DR/BDR/Drother election** usually occurs here on multiaccess networks - aka many routers connected to the same switch without being directly connected to each other.
  - ***ExStart*** - Routers negotiate to become Master/Slave, often based on the highest routerID before exchanging DBD sequence numbers.
  - ***Exchange*** - Both routers will begin to trade DBD packets that summarize their Link-State Database (**LSDBs**) to see the entire topology and filling in the blanks.
  - ***Load*** - Both routers send Link-State Requests (**LS REQ**) packets between each other for missing entries, then receive Link State Updates (**LSUs**) containing full Link State Advertisements (**LSAs**) and acknowledge with **LSAcks**.
  - ***Full*** - Both routers now have their states fully synchronized of their LSDBs and full OSPF adjacency.

### OSPF Areas
- Different areas are used to separate ospf database flooding and information
- It is incredibly useful to keep the topology smaller for tracking, or debugging.
- Smaller blast radius means that a link change or down from a separated area won't cause a full recalculation for all routers on all areas.
- Direct comparison:
- Grouped into Area 0:![alt text](images/R1_OSPF-Database.png)
- Different Areas (Area 0, 1, 2): ![alt text](images/Router1_OSPF-Database.png)
- First image shows that all routers are included inside the database, while the second one lacks Router4 and Router6. The reason why is because Router4 and 6 are in different area, and they are not Area Border Routers (**ABRs**). Thus they are not included in the database.
### Notes 
- Instead of manually going into each interfaces on a router to assign them with *ip ospf 1 area 0*
    - I can go into global conf mode, hit *router ospf 1* and then configure the network ip address and wildcard mask that matches the local interfaces.
    - For example: R3 has gi0/0/0 with 192.168.10.0/29 network and gi0/0/1 with 192.168.0.0/29
    - You would configure *network 192.168.10.0 0.0.0.7 area 0* for gi0/0/0 and *network 192.168.0.0 0.0.0.7 area 0* for gi0/0/1.

- I forgot to configure and enable an interface on R6 Gi0/0/1 for OSPF so it wasn't able to use that specific path to 192.168.40.0/28.

- I changed the bandwidth on the Gi0/0/1 of R6 to 1000 Mbps, which makes the cost of that interface becomes 100.
    - Note: paths are chosen based on the OUT-GOING interface of a device.
