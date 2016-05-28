# Clustering

## Why Cluster?
A load balancer is typically used to provide high availability of backend servers by sending traffic to _healthy _servers and not sending traffic to _faulty _or _down _ones.  However should the load balancer itself go down, you'll lose this ability.  However you can deploy Karma Load Balancer in a clustered pair so that should the active load balancer fail, the standby one will take over the traffic automatically.  This will ensure a high level of uptime and allow for maintenance (taking each load balancer down for updates etc).

## Clustering requirements
For clustering to function correctly you will need to ensure the following:
* The time of each KLB is in sync.  Configuring appropriate time servers should ensure this.
* DNS should be configured appropriately and working.
* Ensure that each KLB host can ping each other.
* It is recommended to use a dedicated interface for clustering.
* Nodes and the clustering IP address should be in the same subnet.

## Creveats
* You should configure the clustering interface and server farm config on the node you wish to become the master node.
* Any configuration on the slave node will be lost.
* The cluster service uses multicast and VVRP packets so these must be supported by your network switches.
* On physical servers you can use a cross-over cable between the servers if you prefer (you will need to select the option during configuration).

## Configuration
* In the Web GUI, select Settings->Interfaces and add a new Virtual Interface.  Name the interface appropriately (i.e. 'cl') and give it an IP address in the same range as your nodes.
* Select Settings->Cluster and select the interface configured in the previous step for the Virtual IP, click on Save VIP.
* Enter the Remote hostname for the slave node and IP address.
* Set the cluster ID appropriately - it should be a unique number (1-255) per cluster at your site.
* Set the dead ratio appropriately - this is the number of seconds each node should wait before it decides a peer is dead.
* Click on Save.
 