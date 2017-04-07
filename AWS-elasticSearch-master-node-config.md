##About Dedicated Master Nodes

Amazon Elasticsearch Service (Amazon ES) uses dedicated master nodes to increase cluster stability. A dedicated master node is a cluster node that performs cluster management tasks, but does not hold data or respond to data upload requests. This offloading of cluster management tasks increases the stability of your Elasticsearch clusters.

Note
We recommend that you allocate three dedicated master nodes for each Amazon ES domain in production.
A dedicated master node performs the following cluster management tasks:

Tracks all nodes in the cluster
Tracks the number of indices in the cluster
Tracks the number of shards belonging to each index
Maintains routing information for nodes in the cluster
Updates the cluster state after state changes, such as creating an index and adding or removing nodes in the cluster
Replicates changes to the cluster state across all nodes in the cluster
Monitors the health of all cluster nodes by sending heartbeat signals, periodic signals that monitor the availability of the data nodes in the cluster

## AWS elasticSearch Service setting
For Dedicated master instance count, choose the number of instances for the dedicated master node.
We recommend choosing an odd number of instances to avoid potential Amazon ES issues, such as the split brain issue. The default and recommended number is three.

http://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/es-createupdatedomains.html#es-createdomains-configure-cluster

##Master instance type chosen

http://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/es-managedomains.html#es-managedomains-dedicatedmasternodes