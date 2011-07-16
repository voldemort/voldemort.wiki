Voldemort has changed a lot since its last release around a year back. I've tried to document every new feature that we've added over the past one year along with the necessary upgrading that would be required to get this running. Some of them are massive changes and some are small. So it would be advisable to first test out all these changes in some sort of staging environment before pushing to your production Voldemort instances. 

<h4> Read-only stores </h4>
A lot has changed for read-only stores over the past one year. In general our aim has been to (a) improve the experience of pushing / swapping stores (b) aiding in rebalancing. 

<h3>Directory structure change</h3>
The first most important change we made to the read-only stores is the directory structure to store the static files. The old format was as follows : 
    
    my_store/
       version-0/
            0.data
            0.index
       version-1/
            0.data
            0.index

The process of updating to a newer version of data from Hadoop was initiated by a tool and would execute the following steps 

* Tool sends message to all nodes to fetch data from HDFS in parallel to some temporary directory
* All voldemort nodes fetch data from HDFS in parallel to some temporary directory
* Once all fetches are complete, tool tells all nodes to swap
* Swap on a single node is as follows 
    - Shutdown all files in version-0 ( which is the one serving the traffic )
    - Rename version-[n] to version-[n+1] and so on, till version-0 becomes version-1
    - Move the temporary directory to version-0
    - Open the files in version-0

This approach has a couple of problems - (a) Maintenance of the temporary folder can go out of control once we have too many stores. And debugging failures was tough since we didn't know exactly which temporary folder data would be stored in (b) Un-intuitive versioning format

So we decided to change this to a slightly different format. The new format is as follows 

      my_store/
          version-134/
             0.data
             0.index
          version-135/
             0.data
             0.index
          latest -> version-135

We completely reversed the number nomenclature. This way the user could mention a version number while pushing ( as long as its a number greater than the current latest ). So now the tool executes the following steps - 

* If user has specified version number, do necessary checks and create version-[no] folder, else just do version-[current_greatest + 1]. Start fetching to it...
* Once all fetches are done, tool tells all nodes to swap
* Swap on a single node is as follows 
    - Shut down the version directory pointed by latest symbolic link 
    - Change symbolic link to new folder
    - Open the files in the version directory pointed by symbolic links

So now by fetching to the same folder we are centralizing the location of data and making debugging easier. Also swapping is easier - a change in the symbolic link compared to multiple file renames. Finally having chronologically increasing numbers allowed users to understand which version they are pushing. Users can use this to push version = timestamps and get thereby get their push history. 

To upgrade from the current version you'll need to do a rolling restart while running "./contrib/hadoop-store-builder/bin/grandfather-readonly.sh <current read-only data folder>" on every node. This scripts grandfathers the folder names and inverts the numbers. 

<h3>Better fetching / swap tool</h3>

The old fetch / swap tool would use talk over HTTP and send commands to a servlet running on Voldemort. We had two issues with this
a) In the case of fetch, a long running process, we'd sometime timeout and not even realize what happened ( while the server would still continue fetching )
b) No way of monitoring progress of fetch.

Since we had already planned to consolidate all our "administrative" operations to the admin service we decided to port this functionality over. Thus we have introduced the new "admin based fetch / swap tool" which has is more reliable and reports progress. 

You can run this using ./contrib/hadoop-store-builder/bin/swap-store.sh --admin [ commands ].

<h3> Automatic rollbacks </h3>

Also if you are power user of read-only stores you would have come across two failure scenarios which can be troublesome.

* During a swap on one of the nodes, if a swap fails on one node the rollback will take place, but other nodes will still be using the new version and need to be rolled back manually.
- If a fetch fails on one of the nodes ( thereby stopping further swaps ) , the other nodes still have a copy of the data ( using the new directory format shown above ).

Both of these problems have been solved in the new admin based tool where-in we automatically (a) rollback on other nodes as well (b) delete the redundant data pushed. To get access this look at [AdminStoreSwapper](http://project-voldemort.com/javadoc/all/voldemort/store/readonly/swapper/AdminStoreSwapper.html#AdminStoreSwapper%28voldemort.cluster.Cluster,%20java.util.concurrent.ExecutorService,%20voldemort.client.protocol.admin.AdminClient,%20long,%20boolean,%20boolean%29) class

<h3> Storage format change</h3>
We've tried to maintain backwards compatibility by supporting reading data in the old format ( as shown [here]( http://project-voldemort.com/blog/2009/06/building-a-1-tb-data-cycle-at-linkedin-with-hadoop-and-project-voldemort/ ) ). But over the past one year we've iterated a lot on the storage format to aid rebalancing. In the process we went through two iterations and have finally come up with a storage format which makes rebalancing easy. More about this in the "New features" section.

Let's start by recapping what the old storage format looked like. 
- Diagram + motivation to try different storage formats
- Birthday paradox




<h4> Rebalancing</h4>

<h4> NIO changes </h4>
Over time we started facing a lot of problems with the old thread pool based 

<h4> Hinted handoff</h4>

<h4> Server side transforms</h4>

<h4> Topology aware routing</h4>

<h4> Web Manager</h4>

<h4> New clients</h4>
Eventhough we've paid a lot of emphasis on our Java client ( which does client side routing ), we've seen a lot of traction from Ruby and Python developers. In the latest release we've upgraded both are Python and Ruby clients. Both of these clients depend on server side routing. The Python client supports both raw and binary JSON serialized stores. The Ruby client currently only supports "string" serialized stores. Adding support for clients in other languages is very easy and we have a documentation [here](https://github.com/voldemort/voldemort/wiki/Writing-own-client-for-Voldemort) talking about the protocol implementation. 

More details can be found [here](https://github.com/voldemort/voldemort/blob/master/clients/python/README) and [here](https://github.com/voldemort/voldemort/blob/master/clients/ruby/README.md)

<h4> Key distribution generator</h4>
One of most frequent questions we get from users is what is the best way to create the cluster metadata. We need to answer two questions here while generating the metadata

* How many partitions per node?
* How to map the partitions to a node? 

For both the questions its very tough to say that we have the correct metadata unless we have a metric to measure success. The basic thumbrule for the first question is that we should keep more partitions than the number of nodes. This gives us some buffer space to move the partition ownership to new nodes in the future. But for the mapping part we tend to rely on randomness to give us the best answer. To measure success of your metadata we've created a tool which calculates the skewness of your data. The metric calculated is standard deviation from the fair distribution ( 1 / [ number of nodes ] ). This is calculated by running through a set of random keys and calculating hits for every nodes. A value close to zero means we have a fair distribution. 

To run this tool use ./bin/run-class.sh voldemort.utils.KeyDistributionGenerator
