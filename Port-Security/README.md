In this activity, you will configure and verify port security on a switch. Port security allows you to restrict a port’s ingress traffic by limiting the MAC addresses that are allowed to send traffic into the port.

Part 1: Configure Port Security
a. Access the command line for S1 and enable port security on Fast Ethernet ports 0/1, 0/2, 0/3 and 0/4.

b. Set the maximum so that only one device can access the Fast Ethernet ports 0/1, 0/2, 0/3 and 0/4.

c. Secure the ports so that the MAC address of a device is dynamically learned and added to the running configuration.

d. Set the violation so that the Fast Ethernet ports0/1, 0/2, 0/3 and 0/4 are not disabled when a violation occurs, but a 
notification of the security violation is generated and packets from the unknown source are dropped.

e. Disable all the remaining unused ports. Hint: Use the range keyword to apply this configuration to all the ports simultaneously.

Part 2: Verify Port Security
a. From PC1, ping PC2 and from PC3, PC4.

b. Verify port security is enabled and the MAC addresses of PC1, PC2, PC3 and PC4 were added to the running configuration.

c. Attach Rogue Network to any unused switch port and notice that the link lights are red.

d. Enable the port and verify that Rogue Laptop can ping  PC1, PC2, PC3 and PC4. After verification, shut down the port connected to Rogue Laptop.

e. Disconnect PC4 and connect Rogue Laptop to PC4’s port. Verify that Rogue Laptop is unable to ping PC1, PC2 and PC3.

f. Display the port security violations for the port Rogue Laptop is connected to

g. Disconnect Rouge Laptop and reconnect PC4. Verify PC4 can ping PC1, PC2 and PC3.
