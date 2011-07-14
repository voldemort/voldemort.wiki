This wiki page is a dump of all the MBeans that we expose along with their details. 

# Server side
* voldemort.cluster
   - Cluster 
       - getName() - Gets the name of the cluster as specified in the cluster metadata
       - getNumberOfNodes() - Gets the number of nodes as specified in the cluster metadata
* voldemort.cluster.failuredetector ( Failure detector run on the client on the server side )
   - BannagePeriodFailureDetector ( Bans a node immediately after getting one timeout )
       - getUnavailableNodesBannageExpiration() - List of unavailable nodes and their respective bannage expiration
       - getAvailableNodes() - Gets the available node ids list as a string
       - getUnavailableNodes() - Gets the unavailable node ids list as a string
       - getAvailableNodeCount() - Gets the number of nodes which are available
       - getNodeCount() - Gets the total number of nodes
   - ThresholdFailureDetector ( Bans a node only after passing a minimum threshold of failures )
       - getNodeThresholdStats() - Each node is listed with its status (available/unavailable) and success percentage
       - getAvailableNodes() - Gets the available node ids list as a string
       - getUnavailableNodes() - Gets the unavailable node ids list as a string
       - getAvailableNodeCount() - Gets the number of nodes which are available
       - getNodeCount() - Gets the total number of nodes


# Client side