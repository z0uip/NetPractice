*This project has been created as part of the 42 curriculum by fbenech.*
 
# NetPractice
 
## Description
 
NetPractice is a hands-on introduction to computer networking. It runs entirely in a
web-based training interface: each of the **10 levels** shows a small network
(hosts, switches, routers and sometimes the Internet) that does not work. The goal is to
fix it by filling in the missing or wrong **IP addresses, subnet masks, gateways and
routing table entries** until every objective of the level is met.
 
No code is written for this project. The deliverable is the configuration of each level,
exported as a JSON file from the interface.
 
### Concepts covered
 
| Topic | What it means in practice |
| --- | --- |
| IPv4 addressing | Giving each interface a valid, unique address |
| Subnet masks & CIDR | `255.255.255.0` = `/24`. The mask decides which addresses are on the same network |
| Network & broadcast addresses | The first and last address of a subnet, which hosts can't use |
| Switches | Layer-2 devices with no IP. Everything plugged into one switch shares one subnet |
| Routers | Layer-3 devices with one interface per network, each in a **different** subnet |
| Default gateway | The router interface a host sends traffic to when the destination isn't local |
| Routing tables | `destination → next hop` rules. `default` is the same as `0.0.0.0/0` |
| Public vs private addresses | Private ranges (RFC 1918) can't be reached from the Internet |
 
The first levels deal with hosts on a single network (addresses, masks, switches). Later
levels add routers, routing tables and the Internet, and end with topologies that have
several routers where every packet must be able to travel both ways.
 
## Instructions
 
1. Download the NetPractice archive from the project page on the 42 intranet.
2. Extract it and open `index.html` in a web browser.
3. **Enter your 42 login** in the training interface before you start. The levels are
   generated from it, and your exported files must match it.
4. Solve each level:
   - **Check again** tests your configuration and shows the logs for each objective.
   - **Get my config** downloads `levelX.json` for the current level.
   - Once a level is solved, a button appears to go to the next one.
5. Put the 10 exported files at the **root** of the Git repository:
 
```
.
├── README.md
├── level1.json
├── level2.json
├── ...
└── level10.json
```
