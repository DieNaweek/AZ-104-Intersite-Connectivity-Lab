# AZ-104-Intersite-Connectivity-Lab
Intersite-Connectivity-Lab
# AZ-104-Intersite-Connectivity-Lab

Hands-on AZ-104 lab covering virtual network peering, Network Watcher connection troubleshooting, PowerShell connectivity testing with Run command, and custom routing with user-defined routes. Includes screenshots and practical configuration documentation.

## What I Learned — AZ-104 Intersite Connectivity Lab

### 1. Virtual Networks and Virtual Machines (Screenshots 01–05)

- Created CoreServicesVM (Windows, Standard D2s v3) in the `Core` subnet of CoreServicesVnet, plus a second VM, ManufacturingVM, in a separate virtual network.
- Reviewed the `10.0.0.0/16` address space and how it is split into the `Core` (`10.0.0.0/24`) and `perimeter` (`10.0.1.0/24`) subnets.
- Learned that Azure reserves 5 IP addresses in every subnet, which is why an empty `/24` shows 251 available IPs.

### 2. Network Watcher Connection Troubleshoot (Screenshot 06)

- Tested the connection from CoreServicesVM to ManufacturingVM on RDP port 3389.
- The test failed before peering was configured: the connectivity test was Unreachable (316 of 316 probes failed), the NSG diagnostics showed Deny, and the next hop showed `None` (System Route).
- Learned how Network Watcher shows connectivity, NSG diagnostics, next hop and port checks in one view.

### 3. Virtual Network Peering (Screenshots 07–08)

- Checked the peering from both sides: `CoreServicesVnet-to-ManufacturingVnet` and `ManufacturingVnet-to-CoreServicesVnet`.
- Both show **Fully Synchronized** and **Connected**.
- Learned that peering has to be healthy in both directions for the two networks to talk to each other.

### 4. Testing Connectivity with PowerShell (Screenshots 09–10)

- Used Run command on ManufacturingVM to run PowerShell without needing to RDP in.
- Ran `Test-NetConnection 10.0.0.4 -port 3389` and got `TcpTestSucceeded : True`, so ManufacturingVM (`172.16.0.4`) can now reach CoreServicesVM across the peering.

### 5. Custom Routing (Screenshots 11–18)

- Created the route table `rt-CoreServices` and added a user-defined route called `PerimetertoCore`.
- Route settings: destination `10.0.0.0/16`, next hop type **Virtual appliance**, next hop address `10.0.1.7`.
- Associated the route table with the `Core` subnet.
- Learned that a user-defined route overrides Azure's default system routes, and that the virtual appliance needs IP forwarding enabled.
- No appliance VM was deployed in this lab, so this was a configuration exercise and no traffic actually flows through the route.

### 💡 My Biggest Takeaway

This lab helped me connect the theory to real Azure configurations. I saw a connection fail, fixed it with peering, proved it with a PowerShell test, and then practised steering traffic with a custom route. Network Watcher and Run command are now my go-to tools for troubleshooting connectivity.

Another lab completed, more hands-on experience gained, and another step forward in my cloud journey! 🚀
