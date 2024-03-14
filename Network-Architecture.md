##Welcome to the solos-cloud wiki

The overall goal of Solos Cloud is to provide great cloud service on commodity hardware and networking gear.

###The Networking:

Oxide took a considerable effort to evaluate large data center network architecture choices, as well as many of their engineers having extensive experience


You can read the whole discussion in their [Networking Architecture RFD] (https://rfd.shared.oxide.computer/rfd/0063)

Oxide has created a extraordinary rack based networking stack using custom hardware, and has provided amazing tools and simulators to develop and test this stack. Their solution concentrated on optimizing 7 facets of networking:

- Goal 1: The network needs to be fast
- Goal 2: Single Fault Tolerant
- Goal 3: Scalable
- Goal 4: Fit Existing Constraints
- Goal 5: Relocatable Instances
- Goal 6: Simple Management/Troubleshooting
- Goal 7: Extensible

### The solution they've adopted is distinctly notable:

 - Geneve IP Packet Encapsulation Boundary Services
 - Flexible Virtual Private Network for each group/application
 - Systematic IPv6 addressing for Site/Rack/Server for structured routing tables
 - Static IPv6/64 address for each Server
 - Per Server OTPE (Oxide Transformation Packet Engine) Packet Decapsulation, Transformation and VM Routing, NAT, Firewall, etc.
 - Only Layer 3 switching on the Tofinos
 - Virtio network devices for each vm


### This has numerous direct benefits:
 - The encapsulated packets have delay timing info that aid in finding the fastest multi-path routes
 - Structured routing tables may allow for smaller routing tables.
   - For example, if all 23.X.X.X traffic is handled in a single rack
 - No need for broadcast packets in the rack
 - The incoming Boundary Layer is definitively able to reroute traffic to a migrating service.
 - Layer 3 routing avoids having to emulate ARP and NDP in the rack.
 

## Oxide's Implementation Details:

 - Video: [Building a Rack-Scale Computer with P4 at the Core](https://opennetworking.org/news-and-events/blog/building-a-rack-scale-computer-with-p4-at-the-core/)

 - Oxide & Friends: [Oxide and Friends 2/27/2023 -- Rack-scale Networking](https://www.youtube.com/watch?v=AkWh2Sms3aw)


## Function of Oxide Packet Transformation Engine

The Oxide Packet Transformation Engine (OPTE) is a key software component that receives and transforms all packate arriving on the server. This allows for much higher scaling. It's function on the end server include:

 - Applying Firewall Rules
 - Applying Routing Rules
 - Geneve Encapsulation and Decapsulation
 - Performing NAT rewriting
 - Some amount of traditional 'virtual switch' functionality
 - ARP, NDP, DHCP, and SLAAC support
 - Bandwidth and Flow Monitoring and Enforcement

##Solos Cloud Networking

The choice for Solo Cloud seems to range from using Oxide's Network Architecture as is, to completely reworking it using standard software and hardware hardware. The difficulty with the first, is that all of the networking absorbed into the Solo Rack will need to be processed in software. Rejiggering the software to use conventional networking techniques seems especially daunting.

Although specifically not advised by Oxide, Solos Cloud will start by trying to use the Oxide's Boundary Services network architecture by breaking up a rack into a mini-rack that is small enough to be able to process all of the network traffic in software. For example, rather than having a 32 server rack that shares a hardware Tofino2 switch providing boundary services at billions of packets per second, the Solos Cloud rack will probably only have just 4 compute nodes in a cluster where the headnode server(s) provides the boundary services and routing.


### Solo Cloud Fault Tolerance
If fault tolerance is necessary, two boundary services systems could be utilized, allowing for routing redundancy.


###Oxide's Networking Details:

The Oxide Computer Rack has 3 main switches:
 - One or Two 56 Port 80GB management operator admin switch
 - Two Tofino 2 Layer 2/3 underlay switches running P4 	
   - 32 Ports connect to the rack CPU sleds
   - 32 external facing Ports

Oxide uses a networking language called P4 and a DDM (Delay Driven Multi-path) routing protocol to track and optimize multi-path routing decisions.
