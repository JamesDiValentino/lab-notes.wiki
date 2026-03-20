I configured OSPFv2 using process ID 1 on three routers. placed all networks into area 0. After configuration, I verified neighbors using show ip ospf neighbor, making sure all routers reached FULL state.

I looked at the OSPF routing table using show ip route ospf and saw route costs (65, 129, 128). OSPF selected the lowest-cost paths based on bandwidth, and equal-cost paths were used as load balancers.

I reviewed OSPF process details using show ip ospf 1, identifying router IDs and examining interface lay out