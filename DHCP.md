# DHCP

## Message types
* DHCP Discover Message: UDP 67 a client sends a message in an attempt to locate a dhcp server its sent to the broadcast IP address using all .255
* DHCP Offer Message: UDP 68 server sends this message as a response to a discover message.
* DHCP Request: Request for ip configuration parameters client >specific dhcp server
* DHCP Decline: client to a dhcp server to inform the server Ip address is already in use on the network
* DHCP ACK: server sends a message that includes ip configuration parameters
* DHCP NACK: informs the client that the dhcp server declines the requested ip configuration info
* DHCP Release: clients sends a server a message that the client has released the dhcp lease

## Common Issues
* Router not forwarding broadcast
  * A router does not forward DHCPDISCOVER broadcast messages by default
  * A router needs to be configured to act as a DHCP relay agent if the dhcp client and dhcp server are on different subnets

* DHCP pool out of IP Addresses

* Misconfiguration
  * The range may be off
  * Some addresses might be assigned on the network already 
* Duplicate IP addresses

## DHCP Troubleshooting Commands

* Clear ip dhcp binding * = Releases all current DHCP leases (only if necessary)
* Clear ip dhcp conflict * = Clears all currently identified DHCP conflicts - used during troubleshooting as the first line of attack
* Debug ip dhcp server events = Provides real-time information about DHCP address assignments and database updates
* Debug ip dhcp server packet = Displays real-time decodes of DHCP packets

_Always take a look at interfaces during configuration_

_You must have excluded addresses when there are static assigned networks that may interfere with your dhcp pool_




